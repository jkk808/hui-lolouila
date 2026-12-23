# AdGuard Home and Jellyfin setup

**In short:** each service gets its own small Debian container, installed directly with no Docker. AdGuard goes on `pve2`, with a second copy on `pve`. Jellyfin goes on `pve`. Do AdGuard first.

**Do this after `critical.md`**, so both containers are covered by the daily `pve-backup` job without extra setup.

| Service | Node | CPU | Memory cap | Disk | Web page |
|---|---|---|---|---|---|
| AdGuard Home | `pve2` | 1 core | 512 MB | 4 GB | `http://<ADGUARD_IP>` |
| AdGuard Home (second) | `pve` | 1 core | 256 MB | 4 GB | `http://<ADGUARD2_IP>` |
| Jellyfin | `pve` | 2 cores | 1 GB | 20 GB, plus a USB drive for media | `http://<JELLYFIN_IP>:8096` |

These fit on `pve` alongside Ollama once its cap is about 10 GB (see `ss-farm-hub.md`).

## Before you start

- Pick three unused IPs outside your router's DHCP range.
- Pick three unused container IDs (`pct list` on each node shows that node's).
- **Check ports and power on `pve`.** It will carry power, the USB Ethernet adapter, the backup drive and the media drive. If it has only 2 ports, use a powered USB hub or drives with their own power supply. The laptops' USB-C power is already weak.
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

Inside the container, download the newest release and check it. Find `VER` (for example `v0.107.70`) at https://github.com/AdguardTeam/AdGuardHome/releases.

```bash
apt update && apt install -y wget ca-certificates
cd /tmp
VER=<VERSION>
BASE="https://github.com/AdguardTeam/AdGuardHome/releases/download/${VER}"
wget "$BASE/AdGuardHome_linux_amd64.tar.gz" "$BASE/checksums.txt"
grep ' AdGuardHome_linux_amd64.tar.gz$' checksums.txt | sha256sum -c -
```

**Continue only if it says `OK`:**

```bash
tar -C /opt -xzf AdGuardHome_linux_amd64.tar.gz
/opt/AdGuardHome/AdGuardHome -s install
```

1. Open `http://<ADGUARD_IP>:3000` and finish the setup. Keep port 80 for the web page and 53 for DNS.
2. Test it from a laptop. A blocked address should return `0.0.0.0`:
   ```bash
   nslookup doubleclick.net <ADGUARD_IP>
   ```
3. Set `<ADGUARD_IP>` as the DNS server on **one or two devices** and use it for a day. Undo it on a device by setting its DNS back to automatic.

## 2. Second AdGuard (on `pve`)

Repeat section 1 on `pve` with `<ADGUARD2_CTID>`, `<ADGUARD2_IP>` and `--memory 256`. With two, one node going down doesn't stop browsing.

Copy setting changes to both by hand, or use [adguardhome-sync](https://github.com/bakito/adguardhome-sync) to copy them automatically. Don't use a public DNS server as the second one, or some ads will get through.

## 3. Point the whole house at AdGuard

**Wait until `router-troubleshoot.md` is resolved.** Its steps unplug the MacBooks, which would take DNS down for everyone and muddy the diagnosis.

1. In the router's DHCP settings, set the DNS servers to `<ADGUARD_IP>` and `<ADGUARD2_IP>`, and reconnect your devices.
2. **Check that nothing gets around it.** On a Mac:
   ```bash
   scutil --dns | grep nameserver
   ```
   Only the two AdGuard IPs should appear. If an IPv6 address shows up, the router is handing out its own IPv6 DNS server. Turn off IPv6 in the router, or set its IPv6 DNS to AdGuard (the AdGuard containers would then need IPv6 addresses).

Browsers with "secure DNS" turned on, and iCloud Private Relay, also skip AdGuard. Turn those off on devices where it matters.

Optional: in AdGuard, add DNS rewrites so devices at home can use names like `jellyfin.home` instead of IPs.

To undo everything, set the router's DNS back to automatic.

## 4. Jellyfin (on `pve`)

### Media drive

Use a separate USB drive, not the backup drive. These steps expect ext4. Formatting a drive erases it, so copy anything you need off it first. Find its UUID with `lsblk -f`.

```bash
mkdir -p /mnt/media
echo 'UUID=<MEDIA_UUID> /mnt/media ext4 defaults,nofail 0 2' >> /etc/fstab
systemctl daemon-reload && mount /mnt/media
mkdir -p /mnt/media/movies /mnt/media/shows
chmod -R a+rX /mnt/media
```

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

### Adding media

A Mac can't write to an ext4 drive, so copy files over the network from a Mac at home (`pve` isn't shared on the tailnet):

```bash
rsync -avh --progress "<FOLDER>" root@<PVE_IP>:/mnt/media/movies/
ssh root@<PVE_IP> chmod -R a+rX /mnt/media
```

The `chmod` lets Jellyfin read the new files. Then scan the library in Jellyfin (Dashboard → Libraries → Scan).

### Optional: let the graphics chip convert video

Only needed if a device can't play a file as it is. On `pve`, first check that the graphics device exists:

```bash
ls /dev/dri     # should list renderD128
pct exec <JELLYFIN_CTID> -- getent group render     # the number is <RENDER_GID>
pct set <JELLYFIN_CTID> --dev0 /dev/dri/renderD128,gid=<RENDER_GID>
pct exec <JELLYFIN_CTID> -- usermod -aG render jellyfin
pct reboot <JELLYFIN_CTID>
```

In Jellyfin, go to Dashboard → Playback, choose **VAAPI**, and tick H.264 and HEVC. VAAPI is the safer choice because Quick Sync support on Linux is ending for chips this old.

## Good to know

- **Memory:** `pve` will be tight once Qwen is running, with Ollama capped at about 10 GB. If Jellyfin crashes while scanning, raise its cap to 2 GB and lower Ollama's. If `pve` still runs short, remove Jellyfin: it's the least important service there.
- **Speed:** video conversion will be slow while Qwen is answering. Files that play directly are barely affected.
- **Backups:** the daily job backs up all three containers. **The media drive is not backed up.** If it fails, the media has to be copied again.
- **Away from home:** none of these are shared on the tailnet. Jellyfin would need its own `/32` route and access rule (see `critical.md`, step 4). Don't forward ports on the router.

## Checklist

- [ ] 1. Ports and power on `pve` are enough for both drives
- [ ] 2. AdGuard answers the `nslookup` test
- [ ] 3. One or two devices have used it for a day without problems
- [ ] 4. Second AdGuard is running on `pve`
- [ ] 5. Router points to both AdGuards (**after the router is fixed**)
- [ ] 6. `scutil --dns` shows only the AdGuard IPs
- [ ] 7. Media drive mounts by itself after `pve` restarts
- [ ] 8. A test movie copied over the network plays in Jellyfin
