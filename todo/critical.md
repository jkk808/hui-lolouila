# Critical steps

Do these in order. Replace anything in `<ANGLE BRACKETS>`. Run `pct list` on a node to see container IDs.

- [ ] 1. Upgrade Forgejo from v11 to v15
- [ ] 2. Set up remote access to Proxmox
- [ ] 3. Set up backups

The Raspberry Pi stays a QDevice, plus its sensor database and small AI model. Nothing here runs on it.

---

## 1. Upgrade Forgejo

**Why:** v11 no longer gets security fixes. v15.0 is the long-term support release, supported until July 15, 2027.

### Before you start

- Read the breaking changes for v12, v13, v14 and v15.
- Everyone will have to sign in again.
- Scripts that put an API token in the URL will stop working.
- Unrecognized keys in `/home/git/.ssh/authorized_keys` will stop Forgejo from starting.
- Forgejo blocks downgrades. The only way back is a backup or a reinstall.

Optional while it only holds test repos: take a one-off backup, on `pve`. Forgejo goes offline briefly.

```bash
vzdump <FORGEJO_CTID> --mode stop --compress zstd --storage local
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

### If it breaks and you made a backup (on `pve`)

This replaces the container and loses anything pushed since the backup.

```bash
pct stop <FORGEJO_CTID>
pct restore <FORGEJO_CTID> <BACKUP_FILE> --storage local-lvm --force
pct start <FORGEJO_CTID>
```

---

## 2. Remote access to Proxmox

Share `pve2`, not `pve`

1. **Lock down Proxmox.** Set a strong root password, turn on two-factor (Datacenter → Permissions → Two Factor), and save the recovery keys.

2. **Check the Headscale policy** for broad rules such as a `dst` of `*:*`, and narrow them. Then allow only yourself (this assumes the policy uses `acls`): 

   ```json
   {"action": "accept", "src": ["<YOUR_USER>@"], "dst": ["<PVE2_IP>/32:8006"]}
   ```

NOTE: the PVE2_IP is in headscale as forgejo-jmac 

3. **Advertise the routes**, inside `tailscale-client`:

   ```bash
   tailscale set --advertise-routes=<FORGEJO_IP>/32,<PVE2_IP>/32
   ```

4. **Approve the routes**, on the Azure VM.

### Check (laptop on a phone hotspot, Tailscale connected)

- [ ] `https://<PVE2_IP>:8006` opens (a certificate warning is normal)
- [ ] Forgejo still loads
- [ ] Another user **cannot** open Proxmox

### Adding another service later

Give it a static IP, then repeat steps 2 to 4 with its IP and port. List every existing route each time. Don't forward ports on the home router.

---

## 3. Backups

**Why:** Forgejo exists only on `pve`. The cluster does not copy its data to `pve2`. Do this before any real work goes on Forgejo.

Backups go to a USB drive on `pve2`, formatted as ext4 (formatting erases it). Get its UUID with `lsblk -f`.

### On `pve2`

```bash
apt update && apt install -y nfs-kernel-server
mkdir -p /mnt/backup
echo 'UUID=<DRIVE_UUID> /mnt/backup ext4 defaults,nofail 0 2' >> /etc/fstab
systemctl daemon-reload && mount /mnt/backup
echo '/mnt/backup <PVE_IP>(rw,sync,no_subtree_check,no_root_squash,mp) <PVE2_IP>(rw,sync,no_subtree_check,no_root_squash,mp)' >> /etc/exports
exportfs -ra
```

No USB drive yet? Skip the `fstab` and `mount` lines, remove `,mp` from both places, and keep only a few backups. `pve2` has just 113 GB.

### On `pve`

```bash
pvesm add nfs pve2-backup --server <PVE2_IP> --export /mnt/backup --content backup
pvesm status
```

### Schedule

In Proxmox, go to Datacenter → Backup → Add:

- Storage: `pve2-backup`
- Guests: all
- Time: daily at 03:00
- Mode: Stop
- Retention: 7 daily, 4 weekly, 3 monthly

### Test a restore (on `pve`)

This makes a disconnected copy, so it can't clash with the real one.

```bash
pct restore 999 <BACKUP_FILE> --storage local-lvm --unique
pct set 999 --delete net0
pct start 999
sleep 20; pct exec 999 -- systemctl status forgejo --no-pager
pct stop 999 && pct destroy 999
```

- [ ] `pve2-backup` shows as active
- [ ] A scheduled backup has run
- [ ] The test restore worked
- [ ] A copy is stored outside the house