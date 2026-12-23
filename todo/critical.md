# Critical steps

Do these in order. Replace anything in `<ANGLE BRACKETS>`. Run `pct list` on a node to see container IDs.

- [ ] 1. Upgrade Forgejo from v11 to v15 (on `pve`, where it is now)
- [ ] 2. Move Forgejo to `pve2`
- [ ] 3. Set up backups (drive on `pve`)
- [ ] 4. Set up remote access to Proxmox

**Where things end up** (matches the AI plan in `ss-farm-hub.md`):

| Machine | Runs after this file |
|---|---|
| `pve` (16 GB, 466 GB) | Backup USB drive, shared to both nodes. Later: Ollama |
| `pve2` (8 GB, 113 GB) | `tailscale-client`, Forgejo |
| Raspberry Pi 5 | QDevice, sensor database, small AI model. Nothing here runs on it |

---

## 1. Upgrade Forgejo

**Why:** v11 no longer gets security fixes. v15.0 is the long-term support release, supported until July 15, 2027.

### Before you start

- Tell collaborators: Forgejo is offline for about 15 minutes, and everyone has to sign in again afterwards.
- Read the breaking changes for v12, v13, v14 and v15, and confirm the notes allow upgrading straight from v11 to v15.
- Scripts that put an API token in the URL will stop working.
- Forgejo blocks downgrades. The only way back is a backup.

**Check `authorized_keys`** (inside the Forgejo container). Unrecognized lines stop v15 from starting. Nothing printed means it's fine; otherwise remove or fix those lines first.

```bash
grep -vE '^(# gitea public key|command=")' /home/git/.ssh/authorized_keys
```

**Take a backup (required)**, on `pve`. Note the storage name in the `rootfs` line (for example `local-lvm`); the rollback uses it.

```bash
pct config <FORGEJO_CTID> | grep rootfs
vzdump <FORGEJO_CTID> --mode stop --compress zstd --storage local
ls /var/lib/vz/dump/        # the newest .tar.zst file is <BACKUP_FILE>
```

### Download and verify (inside the Forgejo container)

Check https://forgejo.org/releases/15.x/ for the newest v15 and update `VER`. If the download address fails, copy the links from that page.

```bash
cd /tmp
VER=15.0.14
BASE="https://code.forgejo.org/forgejo/forgejo/releases/download/v${VER}"
wget -O forgejo "$BASE/forgejo-${VER}-linux-amd64"
wget -O forgejo.asc "$BASE/forgejo-${VER}-linux-amd64.asc"
gpg --keyserver keys.openpgp.org --recv EB114F5E6C0DC2BCDD183550A4B61A2DC5923710
gpg --verify forgejo.asc forgejo
```

**Stop here unless you see "Good signature".**

### Upgrade (inside the Forgejo container)

```bash
su git -c "/usr/local/bin/forgejo --config /etc/forgejo/app.ini --work-path /var/lib/forgejo manager flush-queues"
systemctl stop forgejo
install -m 755 /tmp/forgejo /usr/local/bin/forgejo
systemctl start forgejo
journalctl -u forgejo -f
```

Press Ctrl+C once the log settles.

### Check

```bash
su git -c "/usr/local/bin/forgejo --config /etc/forgejo/app.ini --work-path /var/lib/forgejo doctor check --all"
```

- [ ] Doctor reports no problems
- [ ] Sign in, clone and push all work
- [ ] Update the Forgejo version in the README

### If it breaks (on `pve`)

This replaces the container and loses anything pushed since the backup. Use the storage name from `pct config` above.

```bash
pct stop <FORGEJO_CTID>
pct restore <FORGEJO_CTID> /var/lib/vz/dump/<BACKUP_FILE> --storage <ROOTFS_STORAGE> --force
pct start <FORGEJO_CTID>
```

---

## 2. Move Forgejo to `pve2`

**Why:** `pve` is being saved for the AI model. Moving Forgejo before setting up backups means the backup drive only has to be set up once, on the right side.

### Check space (on `pve2`)

Compare the `size=` in Forgejo's `rootfs` line (from step 1) with the free space on `local-lvm`:

```bash
pvesm status
```

### Move (on `pve`)

Forgejo is offline during the move. Take a fresh backup first, since the one from step 1 is from before the upgrade.

```bash
vzdump <FORGEJO_CTID> --mode stop --compress zstd --storage local
pct migrate <FORGEJO_CTID> pve2 --restart --target-storage local-lvm
```

Forgejo keeps its static IP, so the tailnet route doesn't change.

- [ ] `pct list` on `pve2` shows Forgejo running
- [ ] Forgejo loads by name over the tailnet, and clone and push work

---

## 3. Backups

**Why:** the cluster does not copy container data between nodes. If a node's disk fails, its containers are gone without a backup. Do this before any real work goes on Forgejo.

Backups go to a USB drive on `pve`, formatted as ext4 (formatting erases it). Get its UUID with `lsblk -f`. Both nodes reach it as one storage, `pve-backup`.

### On `pve`

```bash
apt update && apt install -y nfs-kernel-server
mkdir -p /mnt/backup
echo 'UUID=<DRIVE_UUID> /mnt/backup ext4 defaults,nofail 0 2' >> /etc/fstab
systemctl daemon-reload && mount /mnt/backup
echo '/mnt/backup <PVE_IP>(rw,sync,no_subtree_check,no_root_squash,mp) <PVE2_IP>(rw,sync,no_subtree_check,no_root_squash,mp)' >> /etc/exports
exportfs -ra
pvesm add nfs pve-backup --server <PVE_IP> --export /mnt/backup --content backup
pvesm status
```

No USB drive yet? Skip the `fstab` and `mount` lines and remove `,mp` from both places. Backups then go on `pve`'s internal disk, which has room but fails along with `pve`.

### Schedule

In Proxmox, go to Datacenter → Backup → Add:

- Storage: `pve-backup`
- Selection mode: All. Once the Ollama container exists, switch to "Exclude selected" and exclude it; its models can be downloaded again.
- Time: daily at 03:00
- Mode: Stop
- Retention: 7 daily, 4 weekly, 3 monthly

**Size check:** after the first run, look at the size of one night's files (`ls -lh /mnt/backup/dump` on `pve`). Retention keeps about 14 copies, so make sure 14 times that fits on the drive.

There are no failure alerts. Check Datacenter → Backup (or the task log) once a week.

### Test a restore (on `pve2`)

This makes a disconnected copy, so it can't clash with the real one. Find `<BACKUP_FILE>` with `pvesm list pve-backup`.

```bash
pct restore 999 <BACKUP_FILE> --storage local-lvm --unique
pct set 999 --delete net0
pct start 999
sleep 20; pct exec 999 -- systemctl status forgejo --no-pager
pct stop 999 && pct destroy 999
```

### If the `pve` laptop dies

`pve2` and the Pi still have 2 of 3 votes, so the cluster keeps working. Plug the backup drive into `pve2`, then:

```bash
mkdir -p /mnt/rescue && mount /dev/disk/by-uuid/<DRIVE_UUID> /mnt/rescue
pvesm add dir rescue --path /mnt/rescue --content backup
pvesm list rescue
pct restore <CTID> <BACKUP_FILE> --storage local-lvm
```

### Not covered by the backup job

- **Proxmox host settings.** Container backups don't include each node's own config. On each node, after any config change:

  ```bash
  tar czf /mnt/pve/pve-backup/host-$(hostname)-$(date +%F).tgz /etc/pve /etc/network/interfaces /etc/hosts
  ```

- **Headscale.** If its database and keys are lost, every machine has to rejoin a new tailnet. On the Azure VM, find the persistent mount with `dokku storage:report <HEADSCALE_APP>`, then copy its contents (database, private keys, `config.yaml`, `acl.hujson`) somewhere off the VM. It contains private keys, so keep the copy encrypted.
- **The Pi's sensor data.** See `ss-farm-hub.md`.

### Copy outside the house (not decided)

A fire or theft would take the cluster and the backup drive together. Options:

- A second USB drive, copied monthly and kept somewhere else
- An encrypted copy sent to the Azure VM
- Cloud storage such as Backblaze B2 (a few dollars a month)

### Checklist

- [ ] `pve-backup` shows as active on both nodes
- [ ] A scheduled backup has run, and 14 copies will fit on the drive
- [ ] The test restore worked
- [ ] Host settings and Headscale are copied
- [ ] A copy is stored outside the house

---

## 4. Remote access to Proxmox

Share `pve2`'s dashboard, not `pve`'s. Either one controls the whole cluster, so this is root access to **both** nodes. Lock it down first.

1. **Lock down Proxmox.** Set a strong root password, turn on two-factor (Datacenter → Permissions → Two Factor), and save the recovery keys.

2. **Update the Headscale policy** (`acl.hujson`). Look for broad rules such as a `dst` of `*:*` and narrow them, but keep the existing Forgejo rule. The `forgejo-jmac` host alias already points to `pve2`'s IP, so add:

   ```json
   {"action": "accept", "src": ["<YOUR_USER>@"], "dst": ["forgejo-jmac:8006"]}
   ```

   Optional: rename the alias to `pve2`. It's the host, not Forgejo, and the current name will mislead whoever reads the policy next. Update every rule that uses it.

   Apply the policy the same way you've applied earlier `acl.hujson` changes.

3. **Advertise the routes**, inside `tailscale-client`. This replaces the advertised list, so include both:

   ```bash
   tailscale set --advertise-routes=<FORGEJO_IP>/32,<PVE2_IP>/32
   ```

4. **Approve the routes**, on the Azure VM. This also replaces the whole approved list, so include both:

   ```bash
   CONTAINER=$(docker ps --filter name=headscale.web --format '{{.Names}}' | head -n1)
   docker exec "$CONTAINER" headscale nodes list
   docker exec "$CONTAINER" headscale nodes approve-routes -i <NODE_ID> -r <FORGEJO_IP>/32,<PVE2_IP>/32
   ```

### Check (laptop on a phone hotspot, Tailscale connected)

- [ ] `https://<PVE2_IP>:8006` opens (a certificate warning is normal)
- [ ] Forgejo still loads
- [ ] From a device signed in as any other user, this times out: `curl -k -m 5 https://<PVE2_IP>:8006`

### Good to know

- SSH isn't shared. Use the dashboard's Shell (click a node → Shell) instead.
- If `pve2` is down, there's no remote access at all, because `tailscale-client` runs on it.

### Adding another service later

Give it a static IP, then repeat steps 2 to 4 with its IP and port. List every existing route each time. Don't forward ports on the home router.
