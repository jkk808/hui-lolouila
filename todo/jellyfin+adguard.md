# AdGuard Home and Jellyfin setup

**In short:** each service gets its own small Debian container, installed directly with no Docker. AdGuard goes on `pve2`, Jellyfin on `pve`. Do AdGuard first.

| Service | Node | CPU | Memory cap | Disk | Web page |
|---|---|---|---|---|---|
| AdGuard Home | `pve2` | 1 core | 512 MB | 4 GB | `http://<ADGUARD_IP>` |
| Jellyfin | `pve` | 2 cores | 1 GB | 20 GB, plus a USB drive for media | `http://<JELLYFIN_IP>:8096` |

## Before you start

- Pick two unused IPs outside your router's DHCP range.
- Pick two unused container IDs (`pct list` on each node shows that node's).
- Download the Debian 13 template on **both** nodes:

```bash
pveam update
pveam available --section system | grep debian-13
pveam download local <TEMPLATE>
```

## 1. AdGuard Home (on `pve2`)

```bash
pct create <ADGUARD_CTID> local:vztmpl/<TEMPLATE> --hostname adguard \
  --unprivileged 1 --features nesting=1 --cores 1 --memory 512 --swap 256 \
  --rootfs local-lvm:4 --nameserver 1.1.1.1 --onboot 1 --start 1 \
  --net0 name=eth0,bridge=vmbr0,ip=<ADGUARD_IP>/24,gw=<ROUTER_IP>
pct enter <ADGUARD_CTID>
```

Inside the container:

```bash
apt update && apt install -y curl ca-certificates
curl -s -S -L https://raw.githubusercontent.com/AdguardTeam/AdGuardHome/master/scripts/install.sh | sh -s -- -v
```

1. Open `http://<ADGUARD_IP>:3000` and finish the setup. Keep port 80 for the web page and 53 for DNS.
2. Test it from a laptop. A blocked address should return `0.0.0.0`:
   ```bash
   nslookup doubleclick.net <ADGUARD_IP>
   ```
3. Set `<ADGUARD_IP>` as the DNS server on **one device** and use it for a day.
4. Then set it as the DNS server in the router's DHCP settings, and reconnect your devices.

**If `pve2` goes down, home browsing stops.** To avoid that, repeat these steps on `pve` with another IP and give the router both. Copy setting changes to both by hand. Don't use a public DNS server as the second one, or some ads will get through.

To undo everything, set the router's DNS back to automatic.

## 2. Jellyfin (on `pve`)

### Media drive

Use a separate USB drive, not the backup drive. These steps expect ext4. Formatting a drive erases it, so copy anything you need off it first. Find its UUID with `lsblk -f`.

```bash
mkdir -p /mnt/media
echo 'UUID=<MEDIA_UUID> /mnt/media ext4 defaults,nofail 0 2' >> /etc/fstab
systemctl daemon-reload && mount /mnt/media
mkdir -p /mnt/media/movies /mnt/media/shows
chmod -R a+rX /mnt/media
```

Run the `chmod` line again after adding files if Jellyfin can't see them.

### Container

```bash
pct create <JELLYFIN_CTID> local:vztmpl/<TEMPLATE> --hostname jellyfin \
  --unprivileged 1 --features nesting=1 --cores 2 --memory 1024 --swap 512 \
  --rootfs local-lvm:20 --nameserver 1.1.1.1 --onboot 1 \
  --net0 name=eth0,bridge=vmbr0,ip=<JELLYFIN_IP>/24,gw=<ROUTER_IP> \
  --mp0 /mnt/media,mp=/media,ro=1
pct start <JELLYFIN_CTID>
pct enter <JELLYFIN_CTID>
```

Jellyfin can read the media but not change or delete it.

Inside the container:

```bash
apt update && apt install -y curl ca-certificates
cd /tmp
curl -s https://repo.jellyfin.org/install-debuntu.sh -O
curl -s https://repo.jellyfin.org/install-debuntu.sh.sha256sum -O
sha256sum -c install-debuntu.sh.sha256sum
```

**Continue only if it says `OK`:**

```bash
bash install-debuntu.sh
```

Open `http://<JELLYFIN_IP>:8096` right away, create your admin account, and add `/media/movies` and `/media/shows` as libraries.

### Optional: let the graphics chip convert video

Only needed if a device can't play a file as it is. On `pve`:

```bash
pct exec <JELLYFIN_CTID> -- getent group render     # the number is <RENDER_GID>
pct set <JELLYFIN_CTID> --dev0 /dev/dri/renderD128,gid=<RENDER_GID>
pct exec <JELLYFIN_CTID> -- usermod -aG render jellyfin
pct reboot <JELLYFIN_CTID>
```

In Jellyfin, go to Dashboard → Playback, choose **VAAPI**, and tick H.264 and HEVC. VAAPI is the safer choice because Quick Sync support on Linux is ending for chips this old.

## Good to know

- **Memory:** `pve` will be tight once Qwen is running. If Jellyfin crashes while scanning, raise its cap to 2 GB and lower Ollama's.
- **Speed:** video conversion will be slow while Qwen is answering. Files that play directly are barely affected.
- **Backups:** Proxmox backs up both containers but not the media drive.
- **Away from home:** neither service is shared on the tailnet. Jellyfin would need its own `/32` route and access rule. Don't forward ports on the router.

## Checklist

- [ ] 1. AdGuard answers the `nslookup` test
- [ ] 2. One device has used it for a day without problems
- [ ] 3. Router points to AdGuard
- [ ] 4. Second AdGuard on `pve` (recommended)
- [ ] 5. Media drive mounts by itself after `pve` restarts
- [ ] 6. A movie plays in Jellyfin