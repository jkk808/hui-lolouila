# PMF Sovereign Stack Prototype: Konohiki

## AI model plan

**In short:** `pve` should run only the AI model. `pve2` runs everything else, including LiteLLM, which decides which model answers each request. The Pi keeps its small model for simple questions.

### Diagram

```mermaid
flowchart TB
    user["Laptop or phone browser"]

    subgraph pve2["pve2: 2019 MacBook Pro, 8 GB"]
        proxy["tailscale-client<br/>remote access"]
        forgejo["Forgejo<br/>port 3000"]
        webui["Open WebUI<br/>chat page, port 8080"]
        litellm["LiteLLM<br/>picks the model"]
    end

    subgraph pve["pve: 2020 MacBook Pro, 16 GB"]
        qwen["Ollama<br/>Qwen3.5 9B"]
        backups["USB backup drive"]
    end

    subgraph pi["Raspberry Pi 5"]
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
    forgejo -.->|"nightly backup"| backups
```

Solid lines are requests. Dotted lines are backups or ideas for later.

### 1. AI model

Runs on `pve`, on the CPU only.

| Model | Download | Estimated speed | Use it for |
|---|---|---|---|
| **Qwen3.5 9B** (first choice) | 6.6 GB | 4–7 tokens/s | Best answers |
| Qwen3.5 4B | 3.3 GB | 8–12 tokens/s | A middle ground if the 9B feels slow |

- If two people ask at once, Ollama makes the second one wait. That's fine for one to three occasional users.
- Turn off the model's "thinking" mode, or answers could take minutes.

### 2. What runs on each node

| Machine | Runs | Why it fits |
|---|---|---|
| `pve` (16 GB) | Ollama + Qwen3.5 9B only | Gets the faster CPU and about 13 GB of RAM |
| `pve2` (8 GB) | Forgejo, Open WebUI, LiteLLM, `tailscale-client` | None of these need much CPU |
| Raspberry Pi 5 | Cluster vote, sensor database, Gemma 4 E2B | Same jobs as today |

- Forgejo gets its own container. Open WebUI and LiteLLM share another one, with 4 GB of RAM.
- **Backups must switch sides.** With Forgejo on `pve2`, the USB backup drive has to go on `pve`. `critical.md` still has the old direction.
- `pve2` becomes the most important machine. If it fails, the chat page, Forgejo and remote access all go down.

#### Move Forgejo (on `pve`)

Forgejo is offline during the move. It keeps its static IP, so the existing route should still work.

```bash
vzdump <FORGEJO_CTID> --mode stop --compress zstd --storage local
pct migrate <FORGEJO_CTID> pve2 --restart --target-storage local-lvm
```

#### Set up Ollama (in a new container on `pve`, 13 GB RAM, 40 GB disk)

```bash
apt update && apt install -y curl zstd ufw
curl -fsSL https://ollama.com/install.sh | sh
mkdir -p /etc/systemd/system/ollama.service.d
cat > /etc/systemd/system/ollama.service.d/override.conf <<'EOF'
[Service]
Environment="OLLAMA_HOST=0.0.0.0"
Environment="OLLAMA_CONTEXT_LENGTH=8192"
Environment="OLLAMA_NUM_PARALLEL=1"
EOF
systemctl daemon-reload && systemctl restart ollama
ufw allow from <WEBUI_IP> to any port 11434 proto tcp
ufw enable
ollama pull qwen3.5:9b-q4_K_M
ollama pull nomic-embed-text
```

Ollama has no password by default, so the firewall lets in only the Open WebUI container. `nomic-embed-text` is a small model LiteLLM uses to compare meanings.

### 3. Model runner on the Pi

The Pi now runs Gemma 4 E2B (Unsloth 4-bit QAT GGUF) with llama.cpp in Docker. LiteRT-LM is Google's program for running models on small devices, and it may be faster.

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

### 4. LiteLLM routing

| Request | Goes to |
|---|---|
| Greetings and quick questions | Gemma on the Pi |
| Code, long answers, harder questions | Qwen on `pve` |
| Phone model | Not decided (see open questions) |

Its automatic routing is still in beta, and it will sometimes guess wrong. Keep each model selectable by hand.

#### `config.yaml` (on `pve2`, not tested yet)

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

```yaml
services:
  litellm:
    image: ghcr.io/berriai/litellm:main-stable
    restart: unless-stopped
    command: ["--config", "/app/config.yaml", "--port", "4000"]
    volumes: ["./config.yaml:/app/config.yaml:ro"]
    environment:
      LITELLM_MASTER_KEY: ${LITELLM_KEY}
  webui:
    image: ghcr.io/open-webui/open-webui:main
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

Open `http://<WEBUI_IP>:8080` and create your account right away. The first account becomes the admin.

### Order

- [ ] 1. Back up Forgejo and move it to `pve2`
- [ ] 2. Set up Ollama and Qwen on `pve`, and measure its speed
- [ ] 3. Set up Open WebUI on `pve2`
- [ ] 4. Measure Gemma's speed on the Pi, then decide on LiteRT-LM
- [ ] 5. Use both models by hand for a week and note what Gemma handles well
- [ ] 6. Add LiteLLM, using those notes for the routing rules
- [ ] 7. Share Open WebUI remotely with its own `/32` route. Never share Ollama

### Open questions

- **Sensor data:** routing a question to the Pi doesn't let Gemma read the SQLite database. That needs a separate tool.
- **Thinking mode:** check that it stays off when Qwen is used through LiteLLM, not only when it's used directly.

## ʻIke ʻāina Backups

Plan as of December 22, 2026. Nothing here is built yet. Replace anything in `<ANGLE BRACKETS>`.

**In short:** the Arduino sends readings to the Pi, which stores them in SQLite. Every hour the Pi sends a copy to the cluster, so the data survives if the Pi breaks. The AI models use the cluster's copy to give insights.

### Diagram

```mermaid
flowchart TB
    arduino["Arduino<br/>reads the sensors"]

    subgraph pi["Raspberry Pi 5"]
        pidb[("Sensor database<br/>SQLite, the original")]
    end

    subgraph pve2["pve2: Open WebUI container"]
        snaps[("Snapshots<br/>latest + past 7 days")]
        archive[("archive.db<br/>every reading, kept permanently")]
        stats["Summary code<br/>averages, highs, lows, trends"]
        webui["Open WebUI<br/>insights and chat"]
    end

    subgraph pve["pve"]
        qwen["Qwen<br/>explains the results"]
        usb[("USB backup drive")]
    end

    arduino -->|"readings"| pidb
    pidb -->|"hourly copy"| snaps
    snaps -->|"new readings only"| archive
    archive --> stats
    stats -->|"results"| qwen
    qwen -->|"plain-language insights"| webui
    archive -.->|"nightly backup"| usb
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

### What each copy protects against

| Problem | What saves the data |
|---|---|
| The Pi breaks | Snapshots on `pve2`. At most, about the last hour of readings is lost |
| Readings are deleted or damaged on the Pi | `archive.db`, or a snapshot from the past week |
| `pve2` breaks | The original on the Pi, and the USB drive on `pve` |

The nightly backup to the USB drive isn't set up yet. Until it is, the data is only on the Pi and `pve2`.

### 1. Prepare the container (on `pve2`)

Run as root inside the container:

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
DEST=sensors@<WEBUI_IP>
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

### 3. Keep every reading (on `pve2`)

A job adds new readings from `sensors.db` to `archive.db` and never deletes any.

**Not written yet.** It depends on how the tables identify each reading. Run this on the Pi to find out:

```bash
sqlite3 <PATH_TO_SENSOR_DB> .schema
```

### 4. Insights

1. Code calculates averages, highs, lows, trends and unusual readings with SQL.
2. Qwen turns the results into plain language. It doesn't do the math, because small models often get it wrong.
3. Start with one daily summary. Add chat questions later, using a few fixed, read-only queries.

Let Open WebUI read the data by adding this to its volumes in `compose.yaml`. Mount the folder, not the file, or it will keep seeing an old copy.

```yaml
- /srv/sensors:/sensors:ro
```

### If the Pi breaks

**Restore the data before collecting new readings.** An empty database could reuse old reading IDs, and the archive might then skip the new readings.

1. Set up the new Pi, but leave the sensor program stopped.
2. On `pve2`, copy the latest snapshot to the Pi:

   ```bash
   pct pull <WEBUI_CTID> /srv/sensors/sensors.db /tmp/sensors.db
   scp /tmp/sensors.db <PI_USER>@<PI_IP>:<PATH_TO_SENSOR_DB>
   ```

3. Start the sensor program and check that new readings appear.
4. Set up the hourly job again. A new Pi has a new key, so update `authorized_keys`.

The new Pi also has to be set up again as the cluster's tie-breaker vote.

### Checklist

- [ ] 1. Set up the `pve2` container
- [ ] 2. Prepare it to receive copies, and send one by hand
- [ ] 3. Turn on the hourly job. The next day, check that `ls -l /srv/sensors` shows a recent time
- [ ] 4. Open a copied snapshot and check that its newest reading is right
- [ ] 5. Set up the nightly USB backup from `pve2` to `pve`
- [ ] 6. Write the archive job
- [ ] 7. Add the daily summary