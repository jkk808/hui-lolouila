# hui-lolouila
my first cluster using two old Macbooks using Proxmox

**Working today:** a private git server (Forgejo) on the cluster, reachable from anywhere over a private network we run ourselves (Headscale).

> Status as of December 2026. Hostnames and some IPs below are placeholders. Everything under "What's running" is built; "Planned changes" is not yet.

## How it fits together

- **Headscale runs on Purple Maiʻa's Azure VM.** It is the self-hosted control server for our private network (the "tailnet"). Every machine that joins talks to it for login, keys, DNS and access rules.
- **The cluster joins the tailnet through one proxy container.** `tailscale-client` is a Tailscale subnet router. It forwards tailnet traffic to Forgejo and nothing else.
- **Git traffic does not pass through Headscale.** Machines connect to the proxy over encrypted WireGuard tunnels, directly where possible and otherwise through Tailscale's public relays, which can't read it.

```mermaid
flowchart TB
    subgraph azure["Azure VM (public)"]
        hs["Headscale<br/>Dokku app, HTTPS"]
    end

    laptop["Laptops with the<br/>Tailscale client"]

    subgraph home["Home network 192.168.1.x"]
        subgraph cluster["Proxmox cluster"]
            subgraph pve2["pve2: 2019 MacBook Pro"]
                router["tailscale-client<br/>cluster proxy"]
            end
            subgraph pve["pve: 2020 MacBook Pro"]
                forgejo["Forgejo<br/>port 3000"]
            end
        end
        pi["Raspberry Pi 5<br/>tie-breaker vote"]
    end

    laptop -. "login, keys, DNS, rules" .-> hs
    router -. "login, keys, DNS, rules" .-> hs
    laptop == "git and web, encrypted" ==> router
    router == "Forgejo only" ==> forgejo
    pi -. "quorum" .- cluster
```

Dotted lines are coordination. Thick lines are actual git and web traffic.

## What's running

| Piece | Where | Notes |
|---|---|---|
| `pve` | 2020 MacBook Pro, 16 GB RAM, 466 GB disk | Proxmox VE 9, replaces macOS |
| `pve2` | 2019 MacBook Pro, 8 GB RAM, 113 GB disk | Proxmox VE 9, replaces macOS |
| QDevice | Raspberry Pi 5 | Third vote, so the cluster keeps working if one node fails |
| Forgejo v11.0.14 | Debian container on `pve` | SQLite database, runs as a systemd service |
| `tailscale-client` | Debian 12 container on `pve2` | Subnet router: the cluster's proxy onto the tailnet |
| Headscale 0.29.0 | Dokku app on the Azure VM | Its database and keys are on a persistent mount |

## What's been done

1. Revived the 2020 MacBook's T2 firmware and installed Proxmox on both laptops.
2. Gave both nodes static IPs over USB Ethernet and joined them into one cluster.
3. Added the Raspberry Pi as a third vote. The cluster reports 3 votes.
4. Installed Forgejo and tested clone, commit and push, including from a second account.
5. Deployed Headscale to the Azure VM with HTTPS.
6. Connected the cluster through the subnet router and shared only Forgejo's address.
7. Added a private hostname for Forgejo and reached it from outside the home network.

## Planned changes

Step-by-step plans live in [`todo/`](todo/). Do them in this order:

| Order | File | What it does |
|---|---|---|
| 1 | [`router-troubleshoot.md`](todo/router-troubleshoot.md) | Two weeks of logging to find why the home router drops a few times a week. Runs alongside the others, but pauses `critical.md` during week 2 |
| 2 | [`critical.md`](todo/critical.md) | Upgrade Forgejo to v15, move it to `pve2`, daily backups to a USB drive on `pve`, remote access to the Proxmox dashboard |
| 3 | [`jellyfin+adguard.md`](todo/jellyfin+adguard.md) | Ad blocking (two AdGuard copies) and a Jellyfin media server. The whole-house DNS switch waits for the router fix |
| 4 | [`ss-farm-hub.md`](todo/ss-farm-hub.md) | Local AI chat (Ollama, Open WebUI, LiteLLM) and hourly sensor backups from the Pi, plus what changes when the Pi moves to a farm |

Where everything ends up:

| Machine | Planned services | Memory used |
|---|---|---|
| `pve` (16 GB) | Ollama + Qwen3.5 9B, Jellyfin, second AdGuard, backup USB drive | about 12.75 GB. Jellyfin goes first if it runs short |
| `pve2` (8 GB) | `tailscale-client`, Forgejo, Open WebUI + LiteLLM, sensors, AdGuard | about 6.5 GB |
| Raspberry Pi 5 (16 GB) | QDevice, sensor database, Gemma 4 E2B | |

Once moved, `pve2` is the most important machine: if it fails, Forgejo, the chat page, the sensor copies and remote access all go down.

## Access

### Forgejo, from anywhere

You need a Headscale key, an access rule that covers your user, and a Forgejo account. Install the Tailscale client, then run:

```bash
sudo tailscale up \
  --login-server=https://headscale.example.org \
  --authkey=<KEY> \
  --accept-routes --accept-dns
```

Open `http://forgejo.example.internal:3000`, or clone:

```bash
git clone http://forgejo.example.internal:3000/<owner>/<repo>.git
```

### Proxmox, from the home network only

- Web dashboard: `https://<node-ip>:8006`, logging in as `root`. Either node shows the whole cluster.
- Shell: `ssh root@<node-ip>`

Proxmox is not shared on the tailnet, so it can't be reached remotely.

## Key configuration

**Share only Forgejo** (inside `tailscale-client`). A single-address `/32` route means the rest of the home network has no path from the tailnet.

```bash
sudo tailscale up --login-server=https://headscale.example.org \
  --advertise-routes=<FORGEJO_IP>/32
```

The container also needs IP forwarding turned on and access to `/dev/net/tun`.

**Approve the route** (on the Azure VM). This command replaces the node's whole approved list, so always include every route you want to keep.

```bash
CONTAINER=$(docker ps --filter name=headscale.web --format '{{.Names}}' | head -n1)
docker exec "$CONTAINER" headscale nodes list
docker exec "$CONTAINER" headscale nodes approve-routes -i <NODE_ID> -r <FORGEJO_IP>/32
```

**Name Forgejo** (Headscale `config.yaml`):

```yaml
dns:
  magic_dns: true
  base_domain: example.internal   # must differ from the Headscale hostname
  extra_records:
    - name: "forgejo.example.internal"
      type: "A"
      value: "<FORGEJO_IP>"
```

**Keep Headscale connections open** (Dokku's nginx include for the app). The defaults buffer the connection and close it after 60 seconds, which makes joining hang.

```nginx
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
proxy_buffering off;
proxy_request_buffering off;
proxy_read_timeout 3600s;
proxy_send_timeout 3600s;
```

## Lessons learned

| Problem | Cause and fix |
|---|---|
| A node drops off the network after an adapter swap | Linux names USB Ethernet adapters by MAC address. Put the new `enx...` name in `/etc/network/interfaces`, then run `ifreload -a`. |
| Joining the tailnet hangs | Check DNS inside the container first (`pct set <CTID> --nameserver 1.1.1.1` on the host), then the nginx settings above. |
| Headscale serves the wrong certificate | `EXPOSE 8080` in the Dockerfile confused Dokku's port mapping. Remove it and set `http:80:8080 https:443:8080`. |
| Headscale rejects the access policy | Usernames in groups need a trailing `@`, such as `ops@`. |
| Forgejo loads by IP but not by name | The client isn't using the tailnet's DNS. Run `sudo tailscale set --accept-dns=true` and reconnect. |

## Known gaps

- Forgejo has no backup and no replication. If `pve` fails, the repositories could be lost. Planned: [`critical.md`](todo/critical.md), step 3.
- Forgejo v11 stopped receiving security fixes in July 2026. Planned: [`critical.md`](todo/critical.md), step 1.
- Headscale still depends on Azure. If the VM is down, new machines can't join. Its database and keys also aren't copied off the VM yet; see [`critical.md`](todo/critical.md), step 3.
- There's no backup copy outside the house, and no alert when a backup fails. Both are open items in [`critical.md`](todo/critical.md).
- The home router drops its internet connection a few times a week, which takes remote access down with it. See [`router-troubleshoot.md`](todo/router-troubleshoot.md).
- Forgejo's hostname failed on one collaborator's Mac, although the IP worked. A fix isn't confirmed.
