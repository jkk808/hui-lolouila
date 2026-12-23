# PMF Sovereign Stack Prototype: Konohiki

**Do `critical.md` first.** It upgrades Forgejo, moves it to `pve2`, and sets up the daily backups this plan relies on.

## AI model plan

**In short:** `pve` runs the AI model, plus two small services. `pve2` runs everything else, including LiteLLM, which decides which model answers each request. The Pi keeps its small model for simple questions.

### Diagram

```mermaid
flowchart TB
    user["Laptop or phone browser"]

    subgraph pve2["pve2: 2019 MacBook Pro, 8 GB"]
        proxy["tailscale-client<br/>remote access"]
        forgejo["Forgejo<br/>port 3000"]
        subgraph webuict["Docker container"]
            webui["Open WebUI<br/>chat page, port 8080"]
            litellm["LiteLLM<br/>picks the model"]
        end
        sensors["Sensors container<br/>copies, archive, summary"]
        adguard["AdGuard"]
    end

    subgraph pve["pve: 2020 MacBook Pro, 16 GB"]
        qwen["Ollama<br/>Qwen3.5 9B"]
        jellyfin["Jellyfin"]
        adguard2["AdGuard (second)"]
        backups["USB backup drive"]
    end

    subgraph pi["Raspberry Pi 5, 16 GB"]
        gemma["Gemma 4 E2B<br/>small model"]
        vote["Cluster vote and<br/>sensor database"]
    end

    phone["Phone model<br/>not decided yet"]

    user -->|"away from home"| proxy
    user -->|"at home"| webui
    proxy --> webui
    proxy --> forgejo
    webui --> litellm
    litellm -->|"simple requests"| gemma
    litellm -->|"harder requests"| qwen
    litellm -.->|"maybe later"| phone
    vote -->|"hourly copy"| sensors
    sensors -->|"daily summary"| webui
    pve2 -.->|"daily backup"| backups
```

Solid lines are requests and data. Dotted lines are backups or ideas for later.

### 1. AI model

Runs on `pve`, on the CPU only.

| Model | Download | Estimated speed | Use it for |
|---|---|---|---|
| **Qwen3.5 9B** (first choice) | 6.6 GB | 4–7 tokens/s | Best answers |
| Qwen3.5 4B | 3.3 GB | 8–12 tokens/s | A middle ground if the 9B feels slow |

- If two people ask at once, Ollama makes the second one wait. That's fine for one to three occasional users.
- Turn off the model's "thinking" mode, or answers could take minutes.
- **Reading the prompt is slow too.** On a CPU, a long question or pasted document can take minutes before the first word appears. Measure both speeds (see below).

### 2. What runs on each node

| Machine | Runs | Memory caps |
|---|---|---|
| `pve` (16 GB) | Ollama + Qwen3.5 9B, Jellyfin, second AdGuard, backup drive | host 1.5 + Ollama 10 + Jellyfin 1 + AdGuard 0.25 = **about 12.75 GB** |
| `pve2` (8 GB) | `tailscale-client`, Forgejo, Open WebUI + LiteLLM, sensors, AdGuard | host 1.5 + proxy 0.25 + Forgejo 1 + WebUI/LiteLLM 3 + sensors 0.25 + AdGuard 0.5 = **about 6.5 GB** |
| Raspberry Pi 5 (16 GB) | Cluster vote, sensor database, Gemma 4 E2B | Plenty of room |

- **If `pve` runs short of memory, remove Jellyfin first.** It's the least important service there.
- `pve2` becomes the most important machine. If it fails, the chat page, Forgejo, the sensor copies and remote access all go down.
- Forgejo moves to `pve2` in `critical.md`, step 2. The backup drive is on `pve`, set up in `critical.md`, step 3.

#### Set up Ollama (on `pve`)

Create the container. Leaving out `--cores` lets it use every CPU thread.

```bash
pct create <AI_CTID> local:vztmpl/<TEMPLATE> --hostname ollama \
  --unprivileged 1 --features nesting=1 --memory 10240 --swap 0 \
  --rootfs local-lvm:40 --nameserver 1.1.1.1 --onboot 1 \
  --net0 name=eth0,bridge=vmbr0,ip=<AI_IP>/24,gw=<ROUTER_IP>,firewall=1
pct start <AI_CTID>
pct enter <AI_CTID>
```

Inside the container. Check the exact tag at https://ollama.com/library/qwen3.5/tags before pulling.

```bash
apt update && apt install -y curl zstd
curl -fsSL https://ollama.com/install.sh | sh
mkdir -p /etc/systemd/system/ollama.service.d
cat > /etc/systemd/system/ollama.service.d/override.conf <<'EOF'
[Service]
Environment="OLLAMA_HOST=0.0.0.0"
Environment="OLLAMA_CONTEXT_LENGTH=8192"
Environment="OLLAMA_NUM_PARALLEL=1"
EOF
systemctl daemon-reload && systemctl restart ollama
ollama pull qwen3.5:9b-q4_K_M
ollama pull nomic-embed-text
```

`nomic-embed-text` is a small model LiteLLM uses to compare meanings.

#### Firewall for Ollama (on `pve`)

Ollama has no password, so only the Open WebUI and sensors containers may reach it. Use Proxmox's firewall; `ufw` often fails inside unprivileged containers.

Turn on the cluster firewall but keep it accepting everything, so nothing changes for the hosts. In `/etc/pve/firewall/cluster.fw` (if the file already exists, only change these options):

```
[OPTIONS]
enable: 1
policy_in: ACCEPT
```

Then create `/etc/pve/firewall/<AI_CTID>.fw`:

```
[OPTIONS]
enable: 1
policy_in: DROP

[RULES]
IN ACCEPT -source <WEBUI_IP> -p tcp -dport 11434
IN ACCEPT -source <SENSORS_IP> -p tcp -dport 11434
```

- [ ] From the WebUI container, `curl http://<AI_IP>:11434` says "Ollama is running"
- [ ] From a laptop, the same command times out

#### Measure it

```bash
ollama run qwen3.5:9b-q4_K_M --verbose
```

After each answer, note the **prompt eval rate** (reading speed) and **eval rate** (writing speed). Try one short question and one long pasted document.

#### Watch the temperature (on `pve`)

Running the model keeps the CPU busy for long stretches. On a T2 Mac under Linux, the fans may not speed up without [`t2fanrd`](https://wiki.t2linux.org/), and a hot laptop that's always plugged in can swell its battery.

```bash
apt install -y lm-sensors
watch -n 5 sensors
```

- [ ] During a long answer, the CPU stays below about 95 °C and the fans speed up
- [ ] Every few months, check the battery isn't swelling (the trackpad or case starts to lift)

### 3. Model runner on the Pi

The Pi now runs Gemma 4 E2B (Unsloth 4-bit QAT GGUF) with llama.cpp in Docker. LiteRT-LM is Google's program for running models on small devices, and it may be faster. With 16 GB of RAM, memory isn't a concern for either; the choice is only about speed.

| Gemma 4 E2B on Pi 5 | Writing speed | Peak memory |
|---|---|---|
| llama.cpp | 4 tokens/s | about 4.4 GB |
| LiteRT-LM | 9 tokens/s | about 1.4 GB |

These are [published results](https://raspberrypi.com/news/mastering-edge-ai-on-raspberry-pi-with-litert-and-gemma) from an 8 GB Pi 5. The llama.cpp test used a different model file from ours.

**Measure first.** Ask the current model a question, then run:

```bash
docker logs <CONTAINER> 2>&1 | grep -i "tokens per second" | tail
```

- **About 4–5 tokens/s:** try LiteRT-LM.
- **About 8 or more:** stay with llama.cpp.

#### If switching

Stop the llama.cpp container but keep it, so you can go back.

```bash
docker stop <CONTAINER>
litert-lm import --from-huggingface-repo=litert-community/gemma-4-E2B-it-litert-lm \
  gemma-4-E2B-it.litertlm gemma4-e2b
litert-lm serve --host 0.0.0.0 --port 9379
```

Allow port 9379 only from `<WEBUI_IP>`. If you turn on a firewall, keep SSH and port 5403 open, because the cluster vote uses 5403.

#### If staying with llama.cpp

Add `--api-key <PI_KEY> --threads 3` to its server command. Docker's published ports usually bypass `ufw`, so the key is what protects it. Three threads leaves a core free for the Pi's other jobs.

### 4. Open WebUI and LiteLLM (on `pve2`)

#### Container

Docker runs inside an unprivileged container, which needs `nesting` and `keyctl`. If a Proxmox update ever breaks Docker here (AppArmor errors have happened), the fallback is a small VM, which costs about 1 GB more RAM.

```bash
pct create <WEBUI_CTID> local:vztmpl/<TEMPLATE> --hostname webui \
  --unprivileged 1 --features nesting=1,keyctl=1 --cores 2 --memory 3072 --swap 1024 \
  --rootfs local-lvm:20 --nameserver 1.1.1.1 --onboot 1 \
  --net0 name=eth0,bridge=vmbr0,ip=<WEBUI_IP>/24,gw=<ROUTER_IP>
pct start <WEBUI_CTID>
pct enter <WEBUI_CTID>
```

Inside, install Docker Engine and the Compose plugin by following the apt repository steps at https://docs.docker.com/engine/install/debian/.

#### Routing

| Request | Goes to |
|---|---|
| Greetings and quick questions | Gemma on the Pi |
| Code, long answers, harder questions | Qwen on `pve` |
| Phone model | Not decided (see open questions) |

LiteLLM's automatic routing is still in beta, and it will sometimes guess wrong. Keep each model selectable by hand.

#### `config.yaml` (in the WebUI container, not tested yet)

```yaml
model_list:
  - model_name: pi-gemma
    litellm_params:
      model: openai/gemma4-e2b
      api_base: http://<PI_IP>:<PORT>/v1   # llama.cpp is usually 8080, LiteRT-LM is 9379
      api_key: <PI_KEY>                    # any text if using LiteRT-LM
  - model_name: pve-qwen
    litellm_params:
      model: ollama_chat/qwen3.5:9b-q4_K_M
      api_base: http://<AI_IP>:11434
  - model_name: embedder
    litellm_params:
      model: ollama/nomic-embed-text
      api_base: http://<AI_IP>:11434
  - model_name: smart-router
    litellm_params:
      model: auto_router/complexity_router
      complexity_router_default_model: pve-qwen
      complexity_router_config:
        tiers:
          SIMPLE: pi-gemma
          MEDIUM: pve-qwen
          COMPLEX: pve-qwen
          REASONING: pve-qwen
        keyword_tier_rules:
          - keywords: ["hello", "sensor reading", "quick question"]
            tier: SIMPLE
          - keywords: ["write code", "debug this", "explain in detail"]
            tier: COMPLEX
        semantic_keyword_matching: true
        embedding_model: embedder
        match_threshold: 0.5
```

#### `compose.yaml` (same folder)

Pin exact versions instead of moving tags like `main`. Pick them from the [Open WebUI releases](https://github.com/open-webui/open-webui/releases) and [LiteLLM releases](https://github.com/BerriAI/litellm/releases) pages, and change them on purpose when upgrading.

```yaml
services:
  litellm:
    image: ghcr.io/berriai/litellm:<LITELLM_TAG>
    restart: unless-stopped
    command: ["--config", "/app/config.yaml", "--port", "4000"]
    volumes: ["./config.yaml:/app/config.yaml:ro"]
    environment:
      LITELLM_MASTER_KEY: ${LITELLM_KEY}
  webui:
    image: ghcr.io/open-webui/open-webui:<WEBUI_TAG>
    restart: unless-stopped
    ports: ["8080:8080"]
    environment:
      OLLAMA_BASE_URL: http://<AI_IP>:11434
      OPENAI_API_BASE_URL: http://litellm:4000/v1
      OPENAI_API_KEY: ${LITELLM_KEY}
    volumes: [webui:/app/backend/data]
volumes:
  webui:
```

```bash
echo "LITELLM_KEY=sk-$(openssl rand -hex 24)" > .env
chmod 600 .env
docker compose up -d
```

The `.env` file is inside the container, so the daily backup covers it.

#### First launch

1. Open `http://<WEBUI_IP>:8080` and create your account right away. The first account becomes the admin.
2. In Admin Panel → Settings → General, turn off new sign-ups. (Open WebUI only reads most environment settings on first launch; after that, change them in the admin settings.)
3. **While testing (order steps 3–5):** use Qwen through the direct Ollama connection. Add the Pi as an extra OpenAI connection in Admin Panel → Settings → Connections (`http://<PI_IP>:<PORT>/v1` with `<PI_KEY>`).
4. **Once LiteLLM is working (step 6):** turn off the direct Ollama connection and the Pi connection in the same place, so models aren't listed twice and requests go through the router.

### Order

- [ ] 1. Finish `critical.md` (Forgejo upgraded, moved to `pve2`, backups running)
- [ ] 2. Set up Ollama and Qwen on `pve`, add its firewall, and measure both speeds and the temperature
- [ ] 3. Set up Open WebUI on `pve2`, connected straight to Ollama
- [ ] 4. Measure Gemma's speed on the Pi, then decide on LiteRT-LM
- [ ] 5. Use both models by hand for a week and note what Gemma handles well
- [ ] 6. Add LiteLLM, using those notes for the routing rules, then turn off the direct connections
- [ ] 7. Share Open WebUI remotely with its own `/32` route and an access rule limited to port `8080` (see `critical.md`, step 4). Never share Ollama

### Open questions

- **Sensor data in chat:** routing a question to the Pi doesn't let Gemma read the SQLite database. The daily summary (below) covers the first need; chat questions about the data need a separate tool later.
- **Thinking mode:** check that it stays off when Qwen is used through LiteLLM, not only directly. Test: ask a question through `smart-router` or `pve-qwen` and check that no thinking text comes back.
- **Who and what it's for:** this is a PMF prototype on personal hardware at home. Before real farm data or other users go in, confirm with PMF what data and which users it may hold.

## ʻIke ʻāina Backups

Plan as of December 22, 2026. Nothing here is built yet. Replace anything in `<ANGLE BRACKETS>`.

**In short:** the Arduino sends readings to the Pi, which stores them in SQLite. Every hour the Pi sends a copy to a small sensors container on `pve2`, so the data survives if the Pi breaks. A nightly job there works out the numbers, has Qwen explain them, and puts the summary in Open WebUI.

### Diagram

```mermaid
flowchart TB
    arduino["Arduino<br/>reads the sensors"]

    subgraph pi["Raspberry Pi 5"]
        pidb[("Sensor database<br/>SQLite, the original")]
    end

    subgraph pve2["pve2: sensors container"]
        snaps[("Snapshots<br/>latest + past 7 days")]
        archive[("archive.db<br/>every reading, kept permanently")]
        stats["Summary job<br/>averages, highs, lows, trends"]
    end

    subgraph pve["pve"]
        qwen["Qwen<br/>explains the results"]
        usb[("USB backup drive")]
    end

    webui["Open WebUI<br/>'ʻIke ʻāina daily' collection"]

    arduino -->|"readings"| pidb
    pidb -->|"hourly copy"| snaps
    snaps -->|"new readings only"| archive
    archive --> stats
    stats -->|"numbers"| qwen
    qwen -->|"plain-language summary"| stats
    stats -->|"upload"| webui
    pve2 -.->|"daily backup job"| usb
    snaps -.->|"restore if the Pi breaks"| pidb
```

Solid lines are the normal flow. Dotted lines are backup and restore.

### Decisions

| Question | Decision | Why |
|---|---|---|
| SQLite or Postgres on the cluster? | SQLite for now | Only one job writes to it, and `pve2` has just 8 GB of RAM |
| When to switch to Postgres? | When several devices write at once, or other apps need the data | The SQLite data can be imported later |
| Does the Pi delete old readings? | No | They won't fill the Pi quickly, and keeping them means more copies |
| What does the cluster keep? | Every raw reading | Daily summaries are an extra, not a replacement |
| Where does it live on the cluster? | Its own small container, not the chat container | Keeps the Pi's SSH access away from the chat page, and the daily backup covers it |
| How is a reading identified? | Sensor ID + timestamp, not the database's row ID | Safe after a restore, and suits LoRa later, where packets can arrive late or twice |

### What each copy protects against

| Problem | What saves the data |
|---|---|
| The Pi breaks | Snapshots on `pve2`. At most, about the last hour of readings is lost |
| Readings are deleted or damaged on the Pi | `archive.db`, or a snapshot from the past week |
| `pve2` breaks | The original on the Pi, and the daily backup on `pve`'s USB drive |

### 1. Create the sensors container (on `pve2`)

```bash
pct create <SENSORS_CTID> local:vztmpl/<TEMPLATE> --hostname sensors \
  --unprivileged 1 --features nesting=1 --cores 1 --memory 256 --swap 256 \
  --rootfs local-lvm:8 --nameserver 1.1.1.1 --onboot 1 \
  --net0 name=eth0,bridge=vmbr0,ip=<SENSORS_IP>/24,gw=<ROUTER_IP>
pct start <SENSORS_CTID>
pct enter <SENSORS_CTID>
```

The daily `pve-backup` job from `critical.md` picks it up automatically.

Inside the container, as root:

```bash
apt update && apt install -y rsync openssh-server python3 sqlite3
adduser --disabled-password --gecos "" sensors
install -d -o sensors -g sensors -m 755 /srv/sensors
install -d -o sensors -g sensors -m 700 /home/sensors/.ssh
```

On the Pi, make a key if you don't have one (`ssh-keygen -t ed25519`, with no passphrase so the hourly job can use it), then show it with `cat ~/.ssh/id_ed25519.pub`.

In the container, put this in `/home/sensors/.ssh/authorized_keys`, all on one line. It lets the Pi write to that folder and do nothing else.

```
command="/usr/bin/rrsync -wo /srv/sensors",restrict <PI_PUBLIC_KEY>
```

```bash
chown sensors:sensors /home/sensors/.ssh/authorized_keys
chmod 600 /home/sensors/.ssh/authorized_keys
```

### 2. Send hourly copies (on the Pi)

Install the tools with `sudo apt install -y sqlite3 rsync`. Save this as `/usr/local/bin/send-sensors.sh`:

```bash
#!/bin/bash
set -euo pipefail
DB=<PATH_TO_SENSOR_DB>
DEST=sensors@<SENSORS_IP>
TMP=$(mktemp -d); trap 'rm -rf "$TMP"' EXIT

# Copy safely while readings are still being written, then check the copy
sqlite3 "$DB" ".timeout 10000" ".backup $TMP/s.db"
sqlite3 "$TMP/s.db" "PRAGMA journal_mode=DELETE;" >/dev/null
[ "$(sqlite3 "$TMP/s.db" 'PRAGMA integrity_check;')" = "ok" ]

rsync -z --chmod=F644 "$TMP/s.db" "$DEST:sensors.db"
rsync -z --chmod=F644 "$TMP/s.db" "$DEST:sensors-$(date +%a).db"
```

Run it once by hand and accept the container's host key:

```bash
sudo chmod +x /usr/local/bin/send-sensors.sh
/usr/local/bin/send-sensors.sh
```

Then run `crontab -e` as the same user and add:

```
0 * * * * /usr/local/bin/send-sensors.sh
```

**Keep the Pi's clock right.** The Pi 5 has a clock chip, but it only keeps time through a power cut with the official RTC battery attached. Without it, a power cut while the router is down could give readings wrong timestamps. Add the battery.

### 3. Keep every reading (in the sensors container)

A job adds new readings from `sensors.db` to `archive.db` and never deletes any.

**Rule:** identify each reading by sensor ID and timestamp. Give `archive.db` a unique key on that pair and add readings with `INSERT OR IGNORE`, so copies of the same reading are skipped and nothing depends on the Pi's row IDs.

**Not written yet.** It depends on the table and column names. Run this on the Pi to find out:

```bash
sqlite3 <PATH_TO_SENSOR_DB> .schema
```

If the readings don't have a sensor ID and timestamp column, add them to the sensor program first.

### 4. Daily summary (in the sensors container)

A nightly job, run by cron after the archive job:

1. Works out averages, highs, lows, trends and unusual readings from `archive.db` with SQL. Qwen doesn't do the math, because small models often get it wrong.
2. Says how old the newest reading is. There are no alerts, so this line is how you'd notice the hourly copies have stopped.
3. Sends the numbers to Qwen on `pve` (`http://<AI_IP>:11434`, which the Ollama firewall allows from this container) and asks for a plain-language summary.
4. Uploads the summary as a file to an Open WebUI knowledge collection named "ʻIke ʻāina daily", using an API key from Open WebUI (Settings → Account → API keys).

In recent Open WebUI versions, the upload is two calls; check them against your version's API docs at `http://<WEBUI_IP>:8080/docs`:

```bash
FILE_ID=$(curl -s -H "Authorization: Bearer <WEBUI_API_KEY>" \
  -F "file=@summary-$(date +%F).md" http://<WEBUI_IP>:8080/api/v1/files/ | python3 -c 'import sys,json; print(json.load(sys.stdin)["id"])')
curl -s -H "Authorization: Bearer <WEBUI_API_KEY>" -H "Content-Type: application/json" \
  -d "{\"file_id\": \"$FILE_ID\"}" http://<WEBUI_IP>:8080/api/v1/knowledge/<KNOWLEDGE_ID>/file/add
```

Start with this one daily summary. Chat questions about the data come later, using a few fixed, read-only queries.

### If the Pi breaks

Readings are identified by sensor and timestamp, so the archive can't skip new readings after a restore. Still, restore first so the Pi keeps its full history.

1. Set up the new Pi, but leave the sensor program stopped.
2. On `pve2`, copy the latest snapshot to the Pi:

   ```bash
   pct pull <SENSORS_CTID> /srv/sensors/sensors.db /tmp/sensors.db
   scp /tmp/sensors.db <PI_USER>@<PI_IP>:<PATH_TO_SENSOR_DB>
   ```

3. Start the sensor program and check that new readings appear.
4. Set up the hourly job again. A new Pi has a new key, so update `authorized_keys`.

The new Pi also has to be set up again as the cluster's tie-breaker vote.

### Checklist

- [ ] 1. Create the sensors container
- [ ] 2. Prepare it to receive copies, and send one by hand
- [ ] 3. Turn on the hourly job. The next day, check that `ls -l /srv/sensors` shows a recent time
- [ ] 4. Open a copied snapshot and check that its newest reading is right
- [ ] 5. Add the RTC battery to the Pi
- [ ] 6. Confirm the readings have a sensor ID and timestamp, then write the archive job
- [ ] 7. Add the daily summary and check it appears in Open WebUI

## From prototype to farm

Today the Arduino and Pi are at home. In a real deployment, both go out to the farm, apart from each other, talking over LoRa. What changes:

| Part | Prototype (home) | Farm |
|---|---|---|
| Cluster tie-breaker vote | The Pi | Must stay at home. Set up another small device as the QDevice before the Pi leaves, or the cluster stops when one node fails |
| Arduino → Pi | Direct connection | LoRa radio. Packets can be lost, late or repeated |
| Timestamps | Pi clock | The Pi timestamps each reading when it arrives. The Arduino adds a sequence number so gaps and repeats are visible |
| Pi → cluster | Home network | The Pi joins the tailnet. The hourly copy goes to the sensors container's tailnet route, with an access rule allowing only Pi → sensors on port 22 |
| Missed copies | Rare | Expected when the farm link drops. Each copy is a full snapshot, so the next one that gets through catches up |
| Remote admin of the Pi | SSH at home | SSH over the tailnet |

**Not decided yet:**

- How the farm reaches the internet (cellular, Starlink, other)
- How the Pi and Arduino are powered (solar and battery?), and what happens to readings during a power cut
- LoRa range and placement between the Arduino and the Pi
