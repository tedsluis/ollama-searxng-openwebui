# Local AI Stack GitOps: Ollama + SearXNG + Open WebUI (Podman Quadlets & Materia)

This repository contains the complete declarative GitOps configuration for a local AI platform on **Fedora Linux**. It consists of six Materia components:

1. **ollama** — LLM inference server with NVIDIA GPU acceleration (CDI) and CPU pinning.
2. **searxng** — Privacy-friendly metasearch engine with JSON output, used by Open WebUI for web search.
3. **open-webui** — Web interface connected to Ollama, SearXNG and an OpenAI-compatible proxy (`genai-proxy`, see 4.9), plus database backups.
4. **renovate** — Self-hosted Renovate that proposes container image updates as pull requests.
5. **monitoring** — Health checks, a daily throughput check and failure notifications via ntfy.
6. **maintenance** — Weekly cleanup of old container images and a timer that keeps the local working copy of this repository up to date.

All image tags are pinned in `attributes/vault.toml` and updated by Renovate; nothing runs on `latest`.

The stack is deployed as **rootful Podman Quadlets** (systemd-managed containers) and orchestrated via **[Prima Materia (`materia`)](https://github.com/stryan/materia)**.

## Overview

This repository provides a complete GitOps configuration for setting up a local AI platform on Fedora Linux, integrating Ollama for large language model inference, SearXNG for private search, and Open WebUI for a user-friendly interface. It uses Podman Quadlets for container management and Materia for orchestration, ensuring reproducible deployments with pinned container versions updated automatically by Renovate. The setup is optimized for systems with NVIDIA GPUs, including CPU pinning, GPU memory reservation, and performance monitoring.

The system architecture is designed for single-user, high-performance AI workloads on Fedora 45, utilizing an Intel Core i5 (14th Gen) CPU with 64GB RAM and an NVIDIA RTX A2000 12GB GPU. Ollama is configured with specific parameters to maximize GPU utilization, including a custom CPU pinning list, context length, and K/V cache settings. SearXNG provides privacy-focused search capabilities, while Open WebUI offers an intuitive web interface for interacting with models. Monitoring components ensure system health through daily checks and failure notifications via ntfy.

The configuration is managed declaratively using Materia, which deploys the system as rootful Podman Quadlets orchestrated by systemd. Automated updates are handled by Renovate, which proposes container image upgrades as pull requests. Backups for Open WebUI's database are performed daily, and GPU performance is monitored to detect potential issues. The setup also includes tools for diagnostics and benchmarking, ensuring optimal system performance and reliability.

---
```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#f9d423', 'primaryTextColor': '#000', 'primaryBorderColor': '#ff6f61'}}}%%
flowchart LR
  %% Host
  subgraph Host["Host (Fedora 45)"]
    Materia["Materia‑sync.timer & service"]
    Systemd["Systemd daemon"]
  end

  %% Materia deploys
  Materia -->|deploys| Ollama["ollama.service (container)"]
  Materia -->|deploys| Searxng["searxng.service (container)"]
  Materia -->|deploys| OpenWebUI["open-webui.service (container)"]
  Materia -->|deploys| Renovate["renovate.service (one‑shot)"]
  Materia -->|deploys| Monitoring["Monitoring units (timers & services)"]
  Materia -->|deploys| Maintenance["Maintenance units (image-prune, repo-pull)"]

  %% Inter‑component relationships
  subgraph Connections["Runtime connections"]
    Ollama -->|http://localhost:11434| OpenWebUI
    Searxng -->|http://localhost:8112| OpenWebUI
    OpenWebUI -->|http://localhost:8111| GenaiProxy["genai-proxy.service (external)"]
  end

  %% Monitoring
  Monitoring -->|checks| StackHealth["stack-healthcheck.service"]
  Monitoring -->|checks| PerfCheck["ollama-perf-check.service"]
  Monitoring -->|checks| BackupCheck["open-webui-backup.service"]
  Monitoring -->|checks| RenovateCheck["renovate.service"]
  Monitoring -->|checks| MateriaCheck["materia-sync.service"]

  %% Alerts
  subgraph Alerts["Failure notifications"]
    StackHealth -.->|fails| Notify["notify-failure@.service"]
    PerfCheck -.->|fails| Notify
    BackupCheck -.->|fails| Notify
    RenovateCheck -.->|fails| Notify
    MateriaCheck -.->|fails| Notify
  end

  %% Timer links
  subgraph Timers["Timers"]
    MateriaTimer["materia-sync.timer"] -->|every 15min| Materia
    MonitorTimer["monitoring timers"] -->|stack-healthcheck.timer| StackHealth
    MonitorTimer -->|ollama-perf-check.timer| PerfCheck
    MonitorTimer -->|open-webui-backup.timer| BackupCheck
  end

  %% Data volumes
  subgraph Volumes["Host volumes"]
    OllamaVol["/usr/share/ollama/.ollama"] --> Ollama
    OpenWebUIDir["/opt/open-webui"] --> OpenWebUI
    GenaiProxyVol["/var/lib/genai-proxy"] --> GenaiProxy
  end

  %% Dependencies
  OpenWebUI -->|depends on| Ollama
  OpenWebUI -->|depends on| Searxng
  OpenWebUI -->|depends on| GenaiProxy

  %% Materia config
  Materia -->|reads config from| Config["/etc/materia/config.toml"]
  Config -.->|source repo| Repo["git://github.com/tedsluis/ollama‑searxng‑openwebui"]

  classDef component fill:#e0f7fa,stroke:#006064,stroke-width:1px;
  classDef host fill:#fff3e0,stroke:#ff6f61,stroke-width:1px;
  classDef timer fill:#fce4ec,stroke:#c2185b,stroke-width:1px;
  classDef alert fill:#ffebee,stroke:#b71c1c,stroke-width:1px;
  classDef volume fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px;

  class Host,Materia,OpenWebUI,Searxng,Ollama,Renovate,Monitoring,Maintenance component;
  class MateriaTimer,MonitorTimer timer;
  class Notify alert;
  class OllamaVol,OpenWebUIDir,GenaiProxyVol volume;
```
---

## 1. System Architecture & Hardware Profile

This configuration is tuned for the following host:

| Component | Specification | Configuration / Optimization |
| :--- | :--- | :--- |
| **OS** | Fedora 45 Linux | SELinux `enforcing`, systemd, Podman 6.1 (Materia requires 5.4 or higher) |
| **CPU** | Intel Core i5 (14th Gen) | 20 logical CPUs on **14 physical cores**:<br>• **6 P-cores** (CPUs `0-11`, two threads each, up to 5000 MHz)<br>• **8 E-cores** (CPUs `12-19`, up to 3700 MHz)<br>• Energy profile: `tuned` set to `throughput-performance` |
| **Memory & Storage** | 64 GB DDR5 RAM & 2 TB NVMe SSD | Enough RAM to run the part of a model that does not fit in VRAM. |
| **GPU** | NVIDIA RTX A2000 12GB | • **12,282 MB VRAM**<br>• **PCIe Gen4 x16**, Bus ID `PCI:1:0:0`<br>• **70 W power cap** (via PCIe slot)<br>• **Driver:** `620.73.04` (CUDA `13.5`) |

### 1.1 Ollama Settings

All values are set in `components/ollama/ollama.container.gotmpl`; the variable ones come from `attributes/vault.toml`.

| Setting | Value | Purpose |
| :--- | :--- | :--- |
| `PodmanArgs=--cpuset-cpus` | `0,2,4,6,8,10,12,13,14,15,16,17,18,19` | One logical CPU per physical core (6 P-cores without their second thread + 8 E-cores). |
| `OLLAMA_CONTEXT_LENGTH` | `16384` | Default context window for every model. |
| `OLLAMA_KV_CACHE_TYPE` | `q8_0` | Halves the memory of the K/V cache; requires Flash Attention. |
| `OLLAMA_FLASH_ATTENTION` | `1` | Required for the quantized K/V cache. |
| `OLLAMA_GPU_OVERHEAD` | `134217728` | Reserves only 128 MB of VRAM as a safety margin. |
| `OLLAMA_NUM_PARALLEL` / `OLLAMA_MAX_LOADED_MODELS` | `1` / `1` | Single-user focus: one request and one loaded model at a time. |
| `OLLAMA_KEEP_ALIVE` | `15m` | A model stays loaded for 15 minutes after its last request. |
| `OLLAMA_HOST` | `127.0.0.1:11434` | Ollama listens on localhost only. |
| `Network=host` | — | Ollama and Open WebUI share the host network stack and talk over `127.0.0.1`. |

Ollama uses 6 inference threads by default on this CPU. Benchmarks on 2026-11-20 showed that more threads (8, 10, 14) are equal or slower, and that an 8k context does not measurably speed up the models that exceed the VRAM.

### 1.2 Reference Benchmark (2026-11-20)

Measured with `ollama-diag bench` (second run, 200 tokens, 16k context). Use these numbers to judge whether the GPU path is healthy.

| Model | On GPU | VRAM | Tokens/s |
| :--- | :--- | :--- | :--- |
| `Gemma3:4b` | 100% | 3.9 GB | 62 |
| `codellama:7B` | 100% | 8.4 GB | 57 |
| `qwen3:30b-a3b` | 98% | 10.9 GB | 50 |
| `mistral:7B` | 100% | 5.6 GB | 47 |
| `gpt-oss:20b` | 90% | 10.9 GB | 43 |
| `gemma4:12b` | 100% | 8.9 GB | 36 |
| `deepseek-coder-v2:16b` | 100% | 10.9 GB | 32 |
| `Gemma3:12B` | 100% | 9.0 GB | 26 |
| `qwen3:14b` / `deepseek-r1:14b` | 100% | 10.1 GB | 24 / 23 |
| `devstral:24b` | 69% | 10.8 GB | 8 |
| `qwen3.8:27b` | 54% | 11.1 GB | 6 |

Without the GPU the same models reach 3 to 23 tokens/s (`Gemma3:4b`: 19, `gpt-oss:20b`: 14).

### 1.3 SearXNG Settings

`components/searxng/settings.yml` extends the SearXNG defaults: JSON output is enabled (required by Open WebUI and `mcp-searxng`), the Tor engines are removed, the limiter is off and slow engines are cut off after 3 to 6 seconds.

`general.contact_url` is set to the URL of this repository. The `wikipedia`, `wikidata` and `openstreetmap` engines refuse to load without it, because those services require a contact address in the User-Agent. SearXNG sends this URL to those three services with every search.

---

## 2. Repository Structure

```text
ollama-searxng-openwebui/
├── MANIFEST.toml                               # Assigns the six components to the Materia host name 'fedora'
├── README.md                                   # This documentation
├── renovate.json                               # Renovate update policy (see 4.4)
├── attributes/
│   └── vault.toml                              # Central variables: ports, paths, image tags, CPU pinning, thresholds
└── components/
    ├── ollama/
    │   ├── MANIFEST.toml                       # Defaults, PostScript and service definition (timeout 900 s)
    │   ├── ollama.container.gotmpl             # Quadlet template for Ollama (GPU via CDI)
    │   └── ollama-prepull.sh.gotmpl            # Pulls the new image before the restart (see 4.4)
    ├── searxng/
    │   ├── MANIFEST.toml                       # Restarts searxng.service when settings.yml or limiter.toml changes
    │   ├── searxng.container.gotmpl            # Quadlet template for SearXNG (127.0.0.1:8112)
    │   ├── searxng-prepull.sh.gotmpl           # Pulls the new image before the restart (see 4.4)
    │   ├── settings.yml                        # SearXNG settings: JSON output, contact URL, Tor engines removed, timeouts
    │   └── limiter.toml                        # Intentionally empty; silences a startup warning
    ├── open-webui/
    │   ├── MANIFEST.toml                       # Restarts open-webui.service when open-webui.env changes
    │   ├── open-webui.container.gotmpl         # Quadlet template for Open WebUI (127.0.0.1:8080)
    │   ├── open-webui.env.gotmpl               # Environment file template
    │   ├── open-webui-prepull.sh.gotmpl        # Pulls the new image before the restart (see 4.4)
    │   ├── open-webui-backup.service.gotmpl    # Daily online backup of the SQLite database
    │   └── open-webui-backup.timer             # Runs the backup at 03:30
    ├── renovate/
    │   ├── MANIFEST.toml                       # Timer only; the container is never restarted by Materia
    │   ├── renovate.container.gotmpl           # One-shot Renovate run
    │   └── renovate.timer                      # Every 6 hours
    ├── maintenance/
    │   ├── MANIFEST.toml                       # Registers both timers
    │   ├── image-prune                         # Script: removes old image tags of this stack (see 4.4)
    │   ├── image-prune.service.gotmpl          # Unit for the image cleanup
    │   ├── image-prune.timer                   # Weekly, Sunday 05:00
    │   ├── repo-pull.service.gotmpl            # Fast-forwards the local working copy (see 4.1)
    │   └── repo-pull.timer                     # Every 30 minutes
    └── monitoring/
        ├── MANIFEST.toml                       # Registers both timers
        ├── notify-failure@.service             # Sends an ntfy message when a unit fails
        ├── ollama-diag                         # Tool: diagnostics, trigger test and benchmark (see 4.7)
        ├── ollama-bench                        # Tool: quick tokens/s measurement of one model
        ├── stack-healthcheck.service.gotmpl    # End-to-end health check (see 4.5)
        ├── stack-healthcheck.timer             # Every 15 minutes (minute 07, 22, 37 and 52)
        ├── ollama-gpu-check                    # Script: is the loaded model on the GPU?
        ├── ollama-perf-check                   # Script: tokens/s of a fixed model against a threshold
        ├── ollama-perf-check.service.gotmpl    # Unit for the throughput check
        └── ollama-perf-check.timer             # Daily at 04:15
```

---

## 3. Host Configuration (Outside this Git Repo)

Several things must be configured directly on the host before Materia can deploy this repository.

### 3.1 Host Performance & NVIDIA GPU Persistence
```bash
# 1. Set the Fedora energy profile to maximum throughput (prevents 800 MHz idle drops on P-cores)
sudo tuned-adm profile throughput-performance

# 2. Keep the NVIDIA driver active (eliminates 2–4 s startup delays between model loads)
sudo systemctl enable --now nvidia-persistenced
```

### 3.2 NVIDIA Container Toolkit & CDI (Container Device Interface)
Podman passes the GPU (`nvidia.com/gpu=all`) to the Ollama container through a CDI specification. The specification is **generated automatically** at every start of `ollama.service` (`ExecStartPre=nvidia-ctk cdi generate --output=/run/cdi/nvidia.yaml`), so it always matches the installed driver. There is no `/etc/cdi/nvidia.yaml`, and nothing has to be re-run after a driver update.

The host only needs the `nvidia-ctk` binary (version 1.17.4 at `/usr/bin/nvidia-ctk` on this host, from the Fedora package `golang-github-nvidia-container-toolkit`):
```bash
# Install the toolkit if nvidia-ctk is missing
sudo dnf install -y golang-github-nvidia-container-toolkit

# Verify after ollama.service has started (shows nvidia.com/gpu=0 and nvidia.com/gpu=all)
nvidia-ctk cdi list
```

### 3.3 Podman API Socket
Materia communicates with Podman via the systemd socket (`/run/podman/podman.sock`):
```bash
sudo systemctl enable --now podman.socket
```

### 3.4 Persistent Data Directories & SELinux Context
Models and Open WebUI user data reside **outside** Materia on the host disk, so they survive container updates:
* **Ollama models (`/usr/share/ollama/.ollama`):** mounted to `/root/.ollama` in the `ollama` container.
* **Open WebUI data (`/opt/open-webui`):** mounted to `/app/backend/data` in the `open-webui` container. Backups are written to `/opt/open-webui/backup`.

Ensure SELinux allows container access to these directories:
```bash
sudo chcon -Rt container_file_t /usr/share/ollama/.ollama
sudo chcon -Rt container_file_t /opt/open-webui
```

### 3.5 Secrets and Host-Only Environment Files
No secret is stored in Git. Create these once on the host:

```bash
# Podman secrets used by the Quadlets
printf '%s' "$(openssl rand -hex 32)" | sudo podman secret create searxng_secret -
printf '%s' '<api key for the OpenAI-compatible endpoint>' | sudo podman secret create openwebui_openai_api_key -

# ntfy topic for failure notifications (used by notify-failure@.service)
echo 'NTFY_URL=https://ntfy.sh/<your-unguessable-topic>' | sudo tee /etc/materia/notify.env
sudo chmod 600 /etc/materia/notify.env

# GitHub token for Renovate
echo 'RENOVATE_TOKEN=<fine-grained personal access token>' | sudo tee /etc/materia/renovate.env
sudo chmod 600 /etc/materia/renovate.env
```

The Open WebUI session key is generated by the container and stored on the data volume (`/opt/open-webui/.webui_secret_key`).

### 3.6 Installing or Upgrading Materia (`v0.8.1`)
The Materia binary and man pages live under `/usr/local`. A first install and an upgrade use the same steps; on a first install, skip the steps marked *(upgrade only)*.

```bash
VERSION=v0.8.1
ARCH=amd64
BASE=https://github.com/stryan/materia/releases/download/${VERSION}
cd "$(mktemp -d)"

# 1. (upgrade only) Show the installed version
materia version

# 2. Download the tarball and the checksums, then verify
curl -fsSLO ${BASE}/materia-${VERSION}-${ARCH}.tar.gz
curl -fsSLO ${BASE}/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS      # must print: materia-v0.8.1-amd64.tar.gz: OK

# 3. (upgrade only) Pause the GitOps timer so that no deploy runs while the binary is replaced
sudo systemctl stop materia-sync.timer
systemctl is-active materia-sync.service           # must print "inactive" before you continue

# 4. (upgrade only) Keep the old binary for a rollback
sudo cp -a /usr/local/bin/materia /usr/local/bin/materia.previous

# 5. Install the binary and the man pages
tar -xzf materia-${VERSION}-${ARCH}.tar.gz
sudo install -m 0755 bin/materia /usr/local/bin/materia
sudo cp -r man/* /usr/local/share/man/ && sudo mandb -q
sudo mkdir -p /etc/materia /var/lib/materia

# 6. Verify: the new version is reported and the plan contains no unexpected changes
materia version
sudo materia plan -c /etc/materia/config.toml

# 7. (upgrade only) Resume the GitOps timer
sudo systemctl start materia-sync.timer
```

* **Signature (optional):** the release signs its checksum file. Download `SHA256SUMS.cosign.bundle` from the same release and the public key from `https://primamateria.systems/cosign.pub`, then run `cosign verify-blob --key cosign.pub --bundle SHA256SUMS.cosign.bundle SHA256SUMS`.
* **Rollback:** `sudo install -m 0755 /usr/local/bin/materia.previous /usr/local/bin/materia`.
* **Why v0.8.1:** the per-service `Timeout` values in the component manifests are honoured while Materia waits for a service to stabilise.

### 3.7 Materia Configuration File (`/etc/materia/config.toml`)
This file is host-specific and not in Git. On this host it defines:
* the Git source over **HTTPS** (the repository is public, so no SSH key is stored on the server), branch `main`;
* file-based attributes with `base_dir = "attributes"`;
* `hostname = "fedora"`, which must match the host entry in `MANIFEST.toml`. This is the name Materia uses for the host; it is independent of the hostname of the operating system (see below);
* a file lock, so that two Materia runs cannot overlap;
* a service timeout of 900 seconds.

Show the effective configuration with `sudo materia config -c /etc/materia/config.toml`.

The operating system has the static hostname `fedora-pc`. Without a static hostname the name changed between `fedora` and `fedora-pc.lan` (assigned by DHCP), which made the journal and the notification titles inconsistent. Set it once:

```bash
sudo hostnamectl set-hostname fedora-pc
hostnamectl --static          # must print fedora-pc
```

### 3.8 Host Paths Generated by Materia
When `materia update` runs, Materia renders the templates to these host paths:
* **Local Git cache:** `/var/lib/materia/source/`
* **Quadlets:** `/etc/containers/systemd/<component>/` — `ollama.container`, `searxng.container`, `open-webui.container`, `renovate.container`
* **Plain systemd units:** `/etc/systemd/system/` — `stack-healthcheck.{service,timer}`, `ollama-perf-check.{service,timer}`, `notify-failure@.service`, `open-webui-backup.{service,timer}`, `renovate.timer`, `image-prune.{service,timer}`, `repo-pull.{service,timer}`
* **Component data:** `/var/lib/materia/components/<component>/` — for example `searxng/settings.yml`, `searxng/limiter.toml`, `open-webui/open-webui.env`, `monitoring/ollama-gpu-check`, `monitoring/ollama-perf-check`, `monitoring/ollama-diag`, `monitoring/ollama-bench`, `maintenance/image-prune`
* **Scripts:** `/usr/local/bin/` — `ollama-prepull.sh`, `searxng-prepull.sh`, `open-webui-prepull.sh`. Materia installs every resource that ends in `.sh` here and runs these three as `PostScript` (see 4.4).

### 3.9 Automated GitOps Sync (`materia-sync.timer`)
A host-managed timer pulls the repository and applies changes every 15 minutes. The units live in `/etc/systemd/system/materia-sync.{service,timer}` and are not part of this repository. The service runs `materia update -c /etc/materia/config.toml`, has a 30-minute timeout and triggers `notify-failure@` when it fails. A drop-in (`materia-sync.service.d/override.conf`) makes it wait at most 5 minutes for DNS, because the timer also fires right after resume from suspend:

```ini
[Service]
ExecStartPre=/usr/bin/timeout 300 /usr/bin/sh -c 'until getent hosts github.com >/dev/null; do sleep 5; done'
```

```bash
systemctl cat materia-sync.service materia-sync.timer    # show the units
systemctl list-timers materia-sync.timer                 # next and last run
```

A push to `main` is therefore rolled out within 15 minutes without any manual step.

The timer fires at minute 00, 15, 30 and 45. `stack-healthcheck.timer` is offset to minute 07, 22, 37 and 52, and `stack-healthcheck.service` and `image-prune.service` are ordered after `materia-sync.service`, so they wait for a rollout that is still running.

### 3.10 Host Tools (`/usr/local/bin`)
* **`jq`** is required by the monitoring scripts and tools: `sudo dnf install -y jq`.
* **`ollama-diag`** — diagnostics, trigger test and benchmark (see 4.7).
* **`ollama-bench`** — quick tokens/s measurement of one model: `ollama-bench <model> [num_thread] [num_ctx]`.

Both tools are versioned in `components/monitoring/` and deployed by Materia to `/var/lib/materia/components/monitoring/`. Materia only places resources that end in `.sh` in `/usr/local/bin`, so the commands `ollama-diag` and `ollama-bench` only exist after you create these wrappers once on the host. The wrappers never need to change:

```bash
for t in ollama-diag ollama-bench; do
  printf '#!/usr/bin/bash\nexec /usr/bin/bash /var/lib/materia/components/monitoring/%s "$@"\n' "$t" | sudo tee /usr/local/bin/$t >/dev/null
  sudo chmod 0755 /usr/local/bin/$t
done
```

Verify with `command -v ollama-diag ollama-bench`; both must print a path under `/usr/local/bin`. Both tools need root, because they call `podman` and read the journal: run them with `sudo`.

To change a tool, edit it in the repository and push; `materia-sync` rolls it out within 15 minutes.

---

## 4. Management & Command Cheatsheet

### 4.1 GitOps & Materia Commands

| Action | Command |
| :--- | :--- |
| **Show installed version** | `materia version` |
| **Check active Materia configuration** | `sudo materia config -c /etc/materia/config.toml` |
| **Display discovered host facts** | `sudo materia facts -c /etc/materia/config.toml` |
| **Validate the local working copy** | `cd /opt/ollama-searxng-openwebui && sudo materia validate --hostname fedora` |
| **Dry-run: preview planned changes** | `sudo materia plan -c /etc/materia/config.toml` |
| **Run without syncing (use local cache)** | `sudo materia --nosync plan -c /etc/materia/config.toml` |
| **Apply changes (sync Git, render, restart)** | `sudo materia update -c /etc/materia/config.toml` |
| **Check for corrupted components (dry-run)** | `sudo materia doctor -c /etc/materia/config.toml` |

`materia validate` takes `--hostname` and reads the repository from the current directory (`--source`). In this subcommand `-c` means `--component`, not the configuration file.

#### Standard GitOps Workflow for Changes
```bash
cd /opt/ollama-searxng-openwebui

# 1. Modify a file (for example attributes/vault.toml or a .gotmpl template)
vi attributes/vault.toml

# 2. Commit and push to GitHub (as your normal user, never with sudo: root-owned files in .git break later pulls)
git pull --ff-only      # usually a no-op: repo-pull.timer keeps the working copy up to date
git add -A
git commit -m "Describe the change"
git push origin main

# 3. Either wait for materia-sync (at most 15 minutes), or apply immediately
sudo materia plan -c /etc/materia/config.toml
sudo materia update -c /etc/materia/config.toml
```

#### Automatic Pull of the Working Copy (`repo-pull.timer`)
Renovate merges pull requests on GitHub several times a week, so the working copy in `/opt/ollama-searxng-openwebui` falls behind. `repo-pull.timer` runs every 30 minutes (minute 10 and 40) and starts `repo-pull.service`, which:

* runs as the owner of the working copy (`repoUser` in `attributes/vault.toml`), never as root;
* fetches `main` over HTTPS into `origin/main`, so that it needs no SSH key;
* fast-forwards the local `main` branch, and only when `main` is checked out.

Local commits, uncommitted changes and other branches are never changed. When `main` cannot be fast-forwarded, the service only logs that and still succeeds.

```bash
journalctl -u repo-pull.service -n 10 --no-pager    # result of the last runs
sudo systemctl start repo-pull.service              # pull now
```

---

### 4.2 Systemd & Quadlet Management
Quadlets are converted into systemd services by `/usr/lib/systemd/system-generators/podman-system-generator`. Manage the containers with `systemctl` and `journalctl`:

| Action | Command |
| :--- | :--- |
| **Status of the three main services** | `sudo systemctl status ollama.service searxng.service open-webui.service` |
| **All timers of this stack** | `systemctl list-timers 'stack-healthcheck*' 'ollama-perf-check*' 'open-webui-backup*' 'renovate*' 'materia-sync*' 'image-prune*' 'repo-pull*'` |
| **Restart a specific service** | `sudo systemctl restart ollama.service` *(or `searxng`, `open-webui`)* |
| **Test Quadlet generation manually (dry-run)** | `/usr/lib/systemd/system-generators/podman-system-generator --dryrun` |
| **Reload units after a manual change** | `sudo systemctl daemon-reload` |
| **Stream live logs** | `journalctl -u ollama.service -f` *(or `open-webui.service`, `searxng.service`)* |

All three main services restart on failure with a backoff from 5 seconds up to 5 minutes, and they keep retrying. Because of these restarts a unit never reaches the `failed` state, so `OnFailure=` alone would never fire. Each service therefore has an `ExecStopPost=` line that starts `notify-failure@` after every run that did not end successfully (a crash, a container killed by its health check, or a failed start). A service that keeps crashing sends a notification for every attempt, at most one per 5 minutes. A normal stop or restart sends nothing.

---

### 4.3 Ollama & LLM Model Management (Inside the Container)
Ollama runs inside a container, so execute `ollama` CLI commands via `sudo podman exec -it ollama ollama <command>`.

*(Tip: add `alias ollama='sudo podman exec -it ollama ollama'` to your `~/.bashrc`.)*

| Action | Command |
| :--- | :--- |
| **List all installed models** | `sudo podman exec -it ollama ollama list` |
| **Show the loaded model and its GPU/CPU split** | `sudo podman exec -it ollama ollama ps` |
| **Download a new model** | `sudo podman exec -it ollama ollama pull gemma4:12b` |
| **Remove a model** | `sudo podman exec -it ollama ollama rm <model_name>` |
| **Benchmark one or more models** | `sudo ollama-diag bench gpt-oss:20b` |
| **Unload a model to free VRAM immediately** | `sudo podman exec -it ollama ollama stop <model_name>` |

Models up to roughly 10 GB run entirely on the GPU with the 16k context. Larger models are split between GPU and CPU and are much slower (see 1.2).

---

### 4.4 Container Image Updates (Renovate) & Disk Cleanup
Image tags are pinned in `attributes/vault.toml`. Do not pull images by hand; **Renovate** runs every 6 hours (`renovate.timer`), detects new tags and opens pull requests against this repository. A merged pull request is rolled out by `materia-sync` within 15 minutes.

| Image | Policy (`renovate.json`) |
| :--- | :--- |
| `ghcr.io/renovatebot/renovate` | Merged automatically. |
| `docker.io/searxng/searxng` | Merged automatically; pull requests are only created on Mondays. |
| `docker.io/ollama/ollama` | Patch releases merged automatically (Mondays); minor and major releases need a manual review. |
| `ghcr.io/open-webui/open-webui` | Never merged automatically; review every pull request, because patch releases can include database migrations. |

```bash
sudo systemctl start renovate.service      # run Renovate now
journalctl -u renovate.service -n 50       # result of the last run
```

`renovate.container` sets `LogDriver=passthrough`. The Renovate unit is a one-shot whose `podman run` stays attached and already writes to the journal; with the default `journald` log driver every line was logged twice. `podman logs renovate` therefore shows nothing: use `journalctl`.

#### Pre-Pull: No Downtime During the Download
`ollama`, `searxng` and `open-webui` each have a `PostScript` in their `MANIFEST.toml` (`<component>-prepull.sh`). Materia runs it after the new Quadlet is written and before the service is restarted. The script pulls the new image while the old container keeps running, so an update interrupts the service for a few seconds instead of for the whole download (about 5 minutes for the 5 GB Ollama image). If the pull fails, the script logs a warning and the service start pulls the image itself, as before.

`PostScript` is marked experimental in Materia v0.8.1. Check after a Materia upgrade that a rollout still logs `pulled <image>` before `Stopping ollama.service`:

```bash
journalctl -u materia-sync.service -u ollama.service --since -1d --no-pager | grep -E 'prepull|pulled|Stopping|Started'
```

#### Disk Cleanup (`image-prune.timer`)
Every update leaves the previous image behind. `image-prune.timer` runs on Sunday at 05:00 and removes old tags of the four images of this stack. Per repository it keeps the newest `keepImageTags` tags (`2` in `attributes/vault.toml`: the current version and one for a rollback) and every image that a container uses. Images that do not belong to this stack are not touched, except for dangling layers.

```bash
sudo systemctl start image-prune.service; journalctl -u image-prune.service -n 20 --no-pager
sudo podman system df                      # disk usage of images, containers and volumes
```

Before the first start of a new Open WebUI version, the service copies the database to `/opt/open-webui/backup/webui.db.pre-<tag>` (see 4.6).

---

### 4.5 Monitoring & Alerting
Every failing unit of this stack sends a message to the ntfy topic in `/etc/materia/notify.env` (`notify-failure@.service`). The answer of ntfy is discarded, so the topic name, which is the only secret, does not end up in the journal. `repo-pull.service` is the exception: it sends no notification. **Treat every `stack-healthcheck` notification as a real incident.**

| Check | Schedule | Fails when |
| :--- | :--- | :--- |
| `stack-healthcheck.service` | Every 15 minutes (minute 07, 22, 37, 52); waits for a running `materia-sync` | The Ollama API, the Open WebUI `/health` endpoint or the SearXNG `/healthz` endpoint does not answer; `nvidia-smi -L` fails inside the Ollama container; a loaded model is less than `minGpuPercent` on the GPU; or Ollama logged `failed to initialize CUDA` in the last 16 minutes. |
| `ollama-perf-check.service` | Daily at 04:15 | `perfModel` generates fewer than `perfMinTps` tokens per second (measured on the second, warmed-up run). |
| `open-webui-backup.service` | Daily at 03:30 | The database backup fails. |
| `renovate.service`, `materia-sync.service` | Every 6 hours / every 15 minutes | The run fails. |
| `image-prune.service` | Weekly, Sunday 05:00 | The cleanup fails. |
| `ollama.service`, `searxng.service`, `open-webui.service` | On every failed run | The container crashes, is killed by its health check or fails to start (see 4.2). |

The thresholds are in `attributes/vault.toml` under `[components.monitoring]`: `minGpuPercent = "20"`, `perfModel = "Gemma3:4b"`, `perfMinTps = "30"`. `Gemma3:4b` reaches about 62 tokens/s on the GPU and about 19 on the CPU, so the threshold separates the two.

```bash
sudo systemctl start stack-healthcheck.service; journalctl -u stack-healthcheck -n 15 --no-pager
sudo systemctl start ollama-perf-check.service; journalctl -u ollama-perf-check -n 3 --no-pager
```

After a GPU incident the CUDA check keeps failing for up to 16 minutes, so one more notification after the fix is expected.

---

### 4.6 Backups
* **Before each new image version:** `open-webui.service` copies `webui.db` (and its `-wal` and `-shm` files) to `/opt/open-webui/backup/*.pre-<tag>` before the container starts. Existing copies are never overwritten, and a failed copy blocks the start.
* **Daily:** `open-webui-backup.timer` writes a consistent online copy to `/opt/open-webui/backup/webui-<date>.db` at 03:30 and deletes copies older than 14 days.
* **Not covered:** `vector_db/` and `uploads/` in `/opt/open-webui`, and the Ollama models. Use a host backup for `/opt/open-webui`; models can be pulled again.

---

### 4.7 GPU & System Diagnostics

`ollama-diag` and `ollama-bench` are installed as wrappers in `/usr/local/bin`; see 3.10 if the commands are not found.

```bash
# 1. Full status: versions, devices, CDI spec, journal and a real GPU load test
sudo ollama-diag status

# 2. Tokens/s and GPU share for all local models, or for the models you name
sudo ollama-diag bench
sudo ollama-diag bench gpt-oss:20b qwen3:30b-a3b

# 3. Check that every model has readable metadata
sudo ollama-diag models

# 4. Find out what removes GPU access (restarts Ollama several times)
sudo ollama-diag triggers

# 5. Monitor real-time GPU utilization, power draw (70 W cap), clock speed and PCIe traffic
nvidia-smi dmon -s pucvmet -d 1

# 6. Check Ollama logs for GPU detection and CUDA errors
journalctl -u ollama.service -b --no-pager | grep -E "inference compute|gpu memory|failed to initialize CUDA"

# 7. Verify SearXNG JSON output on port 8112
curl -s "http://127.0.0.1:8112/search?q=fedora+linux&format=json" | jq '.results | length'
```

A healthy system shows `100% GPU` in `ollama ps` for `Gemma3:4b` and no `failed to initialize CUDA` lines.

---

### 4.8 Known Pitfall: `podman update` Removes GPU Access
Never run `podman update` (for example with `--cpuset-cpus`) against the running Ollama container. The container then loses access to the NVIDIA devices:

* `nvidia-smi` inside the container reports `Failed to initialize NVML: Unknown Error`.
* Ollama logs `ggml_cuda_init: failed to initialize CUDA: no CUDA-capable device is detected`.
* `ollama ps` shows `100% CPU` for every model.

Recovery: `sudo systemctl restart ollama.service`.

Change the CPU pinning only through `cpuPinList` in `attributes/vault.toml`, followed by a deploy. `systemctl daemon-reload`, the health checks and Materia runs do not affect GPU access.

---

### 4.9 Outside This Repository: `genai-proxy`
Open WebUI uses an OpenAI-compatible endpoint at `http://127.0.0.1:8111/v1` (`OPENAI_API_BASE_URL` in `open-webui.env.gotmpl`). That endpoint is the locally built container `localhost/genai-proxy:latest`, started by the host unit `/etc/systemd/system/genai-proxy.service`. It is **not** managed by Materia, not updated by Renovate and not covered by the health checks.

---

### 4.10 Large-Context Model Variants (64k and 128k)

The server default is a 16k context (`OLLAMA_CONTEXT_LENGTH=16384`). Coding agents such as OpenCode need 64k or more. Instead of raising the default for every model, this host uses **model variants**: a variant is a second name for an existing model with a fixed `num_ctx`. A variant shares the weights of its base model, so it costs no extra disk space, and the 16k default stays in place for Open WebUI.

Variants are needed because OpenCode connects through Ollama's OpenAI-compatible `/v1` endpoint and has no setting for Ollama's `num_ctx`; the context has to be fixed on the Ollama side.

The variants are host state: they live in the Ollama model store (`/usr/share/ollama/.ollama`), not in this repository. Recreate them with the commands below after a reinstall.

#### Step 1: Check whether a model is suitable

A model is suitable for a larger context when all three checks pass.

**a. The model supports the context length.** `context length` is the maximum the model was trained for. Never set `num_ctx` higher than this value:

```bash
for m in qwen3-coder:30b gpt-oss:20b gemma4:12b qwen3:30b-a3b; do
  echo "== $m"; sudo podman exec ollama ollama show "$m" | grep -i 'context length'
done
```

Result on this host:

| Model | `context length` | 64k | 128k |
| :--- | :--- | :--- | :--- |
| `qwen3-coder:30b` | 262144 | yes | yes |
| `gemma4:12b` | 262144 | yes | yes |
| `qwen3:30b-a3b` | 262144 | yes | yes |
| `gpt-oss:20b` | 131072 | yes | yes (exactly the maximum) |

**b. The model supports tool calling** (required for OpenCode). The `Capabilities` block of `ollama show` must list `tools`:

```bash
sudo podman exec ollama ollama show qwen3-coder:30b
```

**c. The model still fits on the GPU with the larger context.** Benchmark the base model with the target context before creating a variant. `BENCH_CTX` sets `num_ctx` per request, so nothing has to be changed or deployed:

```bash
sudo BENCH_CTX=65536  ollama-diag bench qwen3-coder:30b gpt-oss:20b gemma4:12b qwen3:30b-a3b
sudo BENCH_CTX=131072 ollama-diag bench qwen3-coder:30b gpt-oss:20b gemma4:12b qwen3:30b-a3b
```

Compare the GPU share and the tokens/s with the 16k values. A model is suitable when the GPU share stays about the same and the speed drops by no more than roughly 10 to 15 percent. Measured on this host (second run, 200 tokens):

| Model | 16k | 64k | 128k |
| :--- | :--- | :--- | :--- |
| `gemma4:12b` | 100% GPU, 8.9 GB, 36 t/s | 100% GPU, 9.3 GB, 36 t/s | 100% GPU, 10.2 GB, 40 t/s |
| `gpt-oss:20b` | 90% GPU, 43 t/s | 89% GPU, 41.5 t/s | 87% GPU, 42.5 t/s |
| `qwen3:30b-a3b` | 98% GPU, 50 t/s | 97% GPU, 44.5 t/s | 97% GPU, 39 t/s |
| `qwen3-coder:30b` | 98% GPU, 54 t/s | 97% GPU, 44 t/s | 97% GPU, 39 t/s |

The columns were measured on different days (2026-11-20 to 2026-11-23, partly before the driver update to 620.70.06); rerun the benchmark for current values. The quantized K/V cache (`OLLAMA_KV_CACHE_TYPE=q8_0`) is the reason the larger context costs so little VRAM.

The benchmark uses a short prompt, so it only shows that the context window fits in memory. With a window that is really full, reading the prompt takes noticeably longer per turn.

#### Step 2: Create the variants

The name of a variant is the base name plus `-64k` or `-128k` in front of the tag, for example `qwen3-coder-64k:30b`.

```bash
# 64k variants
for m in qwen3-coder:30b gpt-oss:20b gemma4:12b qwen3:30b-a3b; do
  name="${m%%:*}-64k:${m##*:}"
  printf 'FROM %s\nPARAMETER num_ctx 65536\n' "$m" \
    | sudo podman exec -i ollama sh -c "cat > /tmp/Modelfile && ollama create $name -f /tmp/Modelfile"
done

# 128k variants (only models whose context length is 131072 or higher)
for m in qwen3-coder:30b gpt-oss:20b gemma4:12b; do
  name="${m%%:*}-128k:${m##*:}"
  printf 'FROM %s\nPARAMETER num_ctx 131072\n' "$m" \
    | sudo podman exec -i ollama sh -c "cat > /tmp/Modelfile && ollama create $name -f /tmp/Modelfile"
done
```

`ollama create` prints `using existing layer` for the weights and creates one small new layer for the parameter. Add `qwen3:30b-a3b` to the second loop if a 128k variant of that model is wanted as well.

#### Step 3: Verify the variants

```bash
# 1. The variants exist
sudo podman exec ollama ollama list | grep -P '(64k|128k)'

# 2. The parameter is stored in the variant
sudo podman exec ollama ollama show qwen3-coder-128k:30b | grep -i num_ctx

# 3. Load a variant and check the real context and the GPU share
sudo ollama-diag bench qwen3-coder-64k:30b qwen3-coder-128k:30b
curl -s http://127.0.0.1:11434/api/generate -d '{"model":"qwen3-coder-128k:30b","prompt":"hi","stream":false}' >/dev/null
sudo podman exec ollama ollama ps
```

`ollama ps` must show the variant with `CONTEXT 65536` or `CONTEXT 131072` and a GPU share close to the benchmark. A lower number in the `CONTEXT` column means Ollama capped the context; use that number as the limit in the client.

Variants on this host:

| Variant | Base model | `num_ctx` |
| :--- | :--- | :--- |
| `qwen3-coder-64k:30b` | `qwen3-coder:30b` | 65536 |
| `qwen3-64k:30b-a3b` | `qwen3:30b-a3b` | 65536 |
| `gpt-oss-64k:20b` | `gpt-oss:20b` | 65536 |
| `gemma4-64k:12b` | `gemma4:12b` | 65536 |
| `qwen3-coder-128k:30b` | `qwen3-coder:30b` | 131072 |
| `gpt-oss-128k:20b` | `gpt-oss:20b` | 131072 |
| `gemma4-128k:12b` | `gemma4:12b` | 131072 |

Remove a variant with `sudo podman exec ollama ollama rm <variant>`; the base model is not affected. Pull the base model again and recreate the variant after a base model update, because a variant keeps pointing at the layers it was created from.

---

### 4.11 OpenCode with Local Models

[OpenCode](https://opencode.ai) is an open-source terminal coding agent. On this host it runs against the local Ollama models with the 64k and 128k variants from 4.10, and it can search the web through the local SearXNG instance. OpenCode and its configuration are per-user host state and are not part of this repository.

#### Rules for this host

* **Run OpenCode as a normal user (`tedsluis`), never as root** and never through `sudo -i`. The agent runs shell commands with the rights of the user who started it.
* **Work in a clone under `~/projects`, never in `/opt/ollama-searxng-openwebui`.** A push to `main` is rolled out to the host within 15 minutes (see 3.9), so the agent must not push; review the diff and push yourself.
* **Do not type `sudo` in the terminal in which OpenCode runs.**
* **Keep the permission prompts on** and do not approve a command you do not understand.

#### Step 1: Install OpenCode

```bash
curl -fsSL https://opencode.ai/install | bash
exec bash -l
opencode --version          # 1.19.6 at the time of writing
mkdir -p ~/.config/opencode
```

This script installs OpenCode 1. OpenCode 2 has its own install script and partly different configuration keys; the configuration below is for OpenCode 1.

`ollama launch opencode` cannot be used here: it belongs to the Ollama CLI on the host, and on this host Ollama runs in a container. OpenCode is therefore configured by hand.

#### Step 2: Prepare the SearXNG MCP server

OpenCode's built-in web search only works with OpenCode's own providers. The MCP server `mcp-searxng` exposes the local SearXNG instance as a search tool instead. It is started by OpenCode through `npx`, so Node.js is required:

```bash
sudo dnf install -y nodejs npm
curl -s 'http://127.0.0.1:8112/search?q=test&format=json' | jq '.results | length'
```

The `curl` test must print a number greater than 0. It only works because JSON output is enabled in `components/searxng/settings.yml`.

`npx -y mcp-searxng` downloads the latest version from npm at every start and runs it with your user rights. To pin the version, install it once with `npm install -g mcp-searxng` and use `"command": ["mcp-searxng"]` in the configuration.

#### Step 3: Configure OpenCode

Create `~/.config/opencode/opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "ollama/qwen3-coder-128k:30b",
  "small_model": "ollama/qwen3-coder-128k:30b",
  "enabled_providers": ["ollama"],
  "share": "disabled",
  "autoupdate": "notify",
  "compaction": { "auto": true, "prune": true, "reserved": 10000 },
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (local)",
      "options": { "baseURL": "http://127.0.0.1:11434/v1", "timeout": 600000 },
      "models": {
        "qwen3-coder-64k:30b":  { "name": "Qwen3 Coder 30B (64k)",  "limit": { "context": 65536,  "output": 8192 } },
        "qwen3-64k:30b-a3b":    { "name": "Qwen3 30B (64k)",        "limit": { "context": 65536,  "output": 8192 } },
        "gpt-oss-64k:20b":      { "name": "gpt-oss 20B (64k)",      "limit": { "context": 65536,  "output": 8192 } },
        "gemma4-64k:12b":       { "name": "Gemma 4 12B (64k)",      "limit": { "context": 65536,  "output": 8192 } },
        "qwen3-coder-128k:30b": { "name": "Qwen3 Coder 30B (128k)", "limit": { "context": 131072, "output": 8192 } },
        "gpt-oss-128k:20b":     { "name": "gpt-oss 20B (128k)",     "limit": { "context": 131072, "output": 8192 } },
        "gemma4-128k:12b":      { "name": "Gemma 4 12B (128k)",     "limit": { "context": 131072, "output": 8192 } }
      }
    }
  },
  "mcp": {
    "searxng": {
      "type": "local",
      "command": ["npx", "-y", "mcp-searxng"],
      "environment": { "SEARXNG_URL": "http://127.0.0.1:8112" },
      "enabled": true
    }
  },
  "agent": {
    "plan": { "permission": { "edit": "deny", "bash": "ask" } }
  },
  "permission": {
    "*": "ask",
    "read": "allow",
    "grep": "allow",
    "glob": "allow",
    "list": "allow",
    "bash": {
      "*": "ask",
      "git status*": "allow",
      "git diff*": "allow",
      "git log*": "allow",
      "ls*": "allow",
      "sudo*": "deny",
      "su *": "deny",
      "git push*": "deny",
      "rm -rf*": "deny",
      "podman update*": "deny",
      "systemctl*": "deny",
      "materia update*": "deny"
    }
  }
}
```

| Key | Meaning on this host |
| :--- | :--- |
| `model` | Default model, written as `ollama/<variant>`. |
| `small_model` | Model for small jobs such as session titles. It is the same as `model`, because Ollama keeps one model loaded (`OLLAMA_MAX_LOADED_MODELS=1`); a different model here would unload and reload the main model for every title. |
| `enabled_providers` | Only the local provider is used, even if API keys for cloud providers exist. |
| `share` | Sessions cannot be shared to an external service. |
| `autoupdate` | `notify` reports a new version but does not install it. |
| `compaction` | Summarises the session when the context is full; `prune` drops old tool output first. |
| `provider.ollama.options.baseURL` | Ollama's OpenAI-compatible endpoint. The `/v1` suffix is required. |
| `provider.ollama.options.timeout` | Ten minutes per request, to cover model loading and long answers. |
| `models.<variant>.limit.context` | Tells OpenCode when to compact. **It must be equal to the `num_ctx` of the variant** (65536 or 131072). If it is higher, the window overflows in Ollama before OpenCode compacts, and tool calls fail silently. |
| `models.<variant>.limit.output` | Maximum number of tokens per answer. |
| `mcp.searxng` | Starts the SearXNG MCP server and passes it the address of the local instance. |
| `agent.plan` | The Plan agent may not edit files. |
| `permission` | Everything asks for approval, except reading and searching. The last matching `bash` pattern wins, so `*` comes first and the denied commands last. |

Only list variants from 4.10 under `models`. A base model such as `gemma4:12b` runs with the 16k server default, so an entry for it with a larger `limit.context` is wrong.

Check that no cloud provider is configured by accident:

```bash
opencode auth list
```

#### Step 4: First run

```bash
mkdir -p ~/projects && cd ~/projects
git clone https://github.com/tedsluis/ollama-searxng-openwebui.git
cd ollama-searxng-openwebui
git switch -c opencode-test
opencode
```

Start with a read-only request, for example: *"Explain what components/monitoring does and list the files it deploys."* While it runs, check in a second terminal that the right variant is loaded:

```bash
sudo podman exec ollama ollama ps
```

Expected: the variant name, `CONTEXT 65536` or `CONTEXT 131072`, and a GPU share as in 4.10. To test the web search, ask for something the model cannot know, such as the latest version of a tool; OpenCode then asks for permission to call the `searxng` tool.

#### Daily use

| Action | How |
| :--- | :--- |
| Start in a project | `opencode` in the project directory |
| Continue the last session | `opencode --continue` |
| Run one prompt without the TUI | `opencode run "..."` |
| Switch between Plan (read-only) and Build | Tab |
| Reference a file | `@path/to/file` |
| Run a shell command yourself | `!command` |
| Choose a model (64k or 128k variant) | `/models` |
| Start a new session | `/new` |
| Open an earlier session | `/sessions` |
| Summarise the context | `/compact` |
| Undo the last turn and its file changes | `/undo`, restore with `/redo` (needs a Git repository) |
| Create project rules in `AGENTS.md` | `/init` |

Guidelines for local models:

* **Plan first, then build.** Let the Plan agent describe the change, then switch to Build with Tab.
* **One small, concrete task per session,** and start a new session (`/new`) for every new task. A full context window is the most common cause of forgotten instructions and repeated work.
* **Choose the context per task.** The 64k variants are faster and sufficient for small, scoped tasks. Use a 128k variant when the model has to read many files. Do not switch models in the middle of a task: every switch reloads the model, and Open WebUI waits in the meantime (`OLLAMA_NUM_PARALLEL=1`).
* **Review every change** with `git diff`, validate with `sudo materia validate --hostname fedora`, then commit and push yourself.

#### Troubleshooting

| Symptom | Cause and fix |
| :--- | :--- |
| The model does not call tools, or answers with raw JSON | The context is too small or full. Check `CONTEXT` in `ollama ps`, check `limit.context`, and start a new session. |
| Long pause before every answer | A model swap. Check that `small_model` equals `model`, and that Open WebUI is not using another model at the same time. |
| OpenCode reports a configuration error at start | A key is not accepted by this OpenCode version. Remove `share`, `read`, `grep`, `glob` and `list` first and try again. |
| The `searxng` tool is missing | Check `node --version`, the `curl` test from step 2, and that `mcp.searxng.enabled` is `true`. |
| Everything is slow and `ollama ps` shows `100% CPU` | The GPU path is broken; see 4.7 and 4.8. |

---

### 4.12 Test results

```bash
$ sudo ollama-diag status

######## STATUS  2026-11-22 15:29:47

== Versions and container
   host:      7.3.4-300.fc45.x86_64, podman 6.2.0
   driver:    620.70.06, NVIDIA RTX A2000 12GB
   nvidia-ctk: /usr/sbin/nvidia-ctk NVIDIA Container Toolkit CLI version 1.17.4
   ollama:    0.40.14
   container: e8bfcfc3d435 docker.io/ollama/ollama:0.40.14 created 4 minutes ago, Up 4 minutes (healthy)
   cpuset:    0,2,4,6,8,10,12,13,14,15,16,17,18,19
   environment:
      NVIDIA_DRIVER_CAPABILITIES=compute,utility
      OLLAMA_FLASH_ATTENTION=1
      OLLAMA_GPU_OVERHEAD=134217728
      OLLAMA_KV_CACHE_TYPE=q8_0
      OLLAMA_CONTEXT_LENGTH=16384
      NVIDIA_VISIBLE_DEVICES=void
      OLLAMA_HOST=127.0.0.1:11434
      OLLAMA_KEEP_ALIVE=15m
      OLLAMA_MAX_LOADED_MODELS=1
      OLLAMA_NUM_PARALLEL=1

== NVIDIA on the host
   modules:   nvidia_uvm(4) nvidia_drm(5) nvidia_modeset(5) nvidia(93) 
   crw-rw-rw-. 1 root root 195,   0 Nov 22 15:25 /dev/nvidia0
   crw-rw-rw-. 1 root root 195, 255 Nov 22 15:25 /dev/nvidiactl
   crw-rw-rw-. 1 root root 507,   0 Nov 22 15:25 /dev/nvidia-uvm
   crw-rw-rw-. 1 root root 507,   1 Nov 22 15:25 /dev/nvidia-uvm-tools
   usage:     3928 MiB, 12282 MiB, 0 %, 34.41, 5.33 W
   processes on the GPU:
      13480, /usr/lib/ollama/llama-server, 3914 MiB

== CDI spec
   /run/cdi/nvidia.yaml (2026-11-22 15:25:08): 13 devices, nvidia-uvm 2x
   /etc/cdi/nvidia.yaml: does not exist

== NVIDIA in the container
   crw-rw-rw-. 1 root root 507,   0 Nov 22 14:25 /dev/nvidia-uvm
   crw-rw-rw-. 1 root root 507,   1 Nov 22 14:25 /dev/nvidia-uvm-tools
   crw-rw-rw-. 1 root root 195,   0 Nov 22 14:25 /dev/nvidia0
   crw-rw-rw-. 1 root root 195, 255 Nov 22 14:25 /dev/nvidiactl
   nvidia-smi -L: GPU 0: NVIDIA RTX A2000 12GB (UUID: GPU-6a78e8fc-9ae2-72c5-9dfe-5c9691078cfc)
   can the container really open the devices?
      /dev/nvidiactl: open OK
      /dev/nvidia0: open OK
      /dev/nvidia-uvm: open OK

== Quick probe: llama-server --list-devices
   Available devices:
     (none)

== Real load test with Gemma3:4b
   currently loaded: Gemma3:4b
   load test                          GPU OK    gpu=100% vram=3934MiB 71.2t/s cuda-errors=0
   NAME         ID              SIZE      PROCESSOR    CONTEXT    RUNNER      UNTIL               
   Gemma3:4b    68ceab7e468a    2.9 GB    100% GPU     16384      llamacpp    14 minutes from now    

== Journal since the container started
   ollama.service active since: Sun 2026-11-22 15:25:24 CET
   first CUDA error: none
   CUDA errors:               0
   discovery timeouts:        0
   'size overflows':          0
   GPU detection at start:
      Nov 22 15:27:10 fedora ollama[2532]: time=2026-11-22T14:27:10.705Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
      Nov 22 15:29:52 fedora ollama[2532]: time=2026-11-22T14:29:52.144Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
   systemd reloads since start:
   NVIDIA kernel messages (last 8):

######## SUMMARY
   - status: Gemma3:4b -> GPU OK (gpu=100%, 71.2 t/s)

   Full output: /root/ollama-diag-20261122-152947.log

$ sudo ollama-diag bench

######## BENCHMARK  2026-11-22 15:29:57  (runs=2, num_ctx=default)
   model                                      gpu%     vram  t/s per run
   gemma4-64k:12b                              100    9248M  20.9  39.5  
   gpt-oss-64k:20b                              89   10850M  35.3  45.4  
   qwen3-64k:30b-a3b                            97   10914M  47.7  48.3  
   qwen3-coder-64k:30b                          97   10914M  46  45.3  
   qwen3-coder:30b                              98   10894M  53.8  54.4  
   gemma4:12b                                  100    8888M  39.2  39.3  
   codellama:7B                                100    8376M  57  57.4  
   deepseek-r1:8b                              100    6262M  42  42.4  
   Gemma3:12B                                  100    9032M  27.3  27.2  
   deepseek-coder-v2:16b                       100   10902M  91.9  93  
   Gemma3:4b                                   100    3934M  68.1  68.3  
   mistral:7B                                  100    5584M  47.3  47.4  
   devstral:24b                                 69   10840M  9  8.5  
   deepseek-r1:14b                             100   10060M  23.7  23.6  
   qwen3:30b-a3b                                98   10894M  54.3  55.6  
   codegemma:7b-instruct                       100    7166M  42.3  42.2  
   huihui_ai/dolphin3-abliterated:latest       100    5890M  43.9  43.8  
   HammerAI/mn-mag-mell-r1:latest              100    8402M  29  29  
   qwen3:14b                                   100   10096M  23.7  23.7  
   gpt-oss:20b                                  90   10886M  46.5  46.5  
   qwen3.8:27b                                  54   11136M  6.6  6.1  

######## SUMMARY
   - bench: gemma4-64k:12b gpu=100% 20.9  39.5  t/s
   - bench: gpt-oss-64k:20b gpu=89% 35.3  45.4  t/s
   - bench: qwen3-64k:30b-a3b gpu=97% 47.7  48.3  t/s
   - bench: qwen3-coder-64k:30b gpu=97% 46  45.3  t/s
   - bench: qwen3-coder:30b gpu=98% 53.8  54.4  t/s
   - bench: gemma4:12b gpu=100% 39.2  39.3  t/s
   - bench: codellama:7B gpu=100% 57  57.4  t/s
   - bench: deepseek-r1:8b gpu=100% 42  42.4  t/s
   - bench: Gemma3:12B gpu=100% 27.3  27.2  t/s
   - bench: deepseek-coder-v2:16b gpu=100% 91.9  93  t/s
   - bench: Gemma3:4b gpu=100% 68.1  68.3  t/s
   - bench: mistral:7B gpu=100% 47.3  47.4  t/s
   - bench: devstral:24b gpu=69% 9  8.5  t/s
   - bench: deepseek-r1:14b gpu=100% 23.7  23.6  t/s
   - bench: qwen3:30b-a3b gpu=98% 54.3  55.6  t/s
   - bench: codegemma:7b-instruct gpu=100% 42.3  42.2  t/s
   - bench: huihui_ai/dolphin3-abliterated:latest gpu=100% 43.9  43.8  t/s
   - bench: HammerAI/mn-mag-mell-r1:latest gpu=100% 29  29  t/s
   - bench: qwen3:14b gpu=100% 23.7  23.7  t/s
   - bench: gpt-oss:20b gpu=90% 46.5  46.5  t/s
   - bench: qwen3.8:27b gpu=54% 6.6  6.1  t/s

   Full output: /root/ollama-diag-20261122-152957.log

$ sudo ollama-diag models

######## MODELS  2026-11-22 15:41:27
   gemma4-64k:12b                             OK
   gpt-oss-64k:20b                            OK
   qwen3-64k:30b-a3b                          OK
   qwen3-coder-64k:30b                        OK
   qwen3-coder:30b                            OK
   gemma4:12b                                 OK
   codellama:7B                               OK
   deepseek-r1:8b                             OK
   Gemma3:12B                                 OK
   deepseek-coder-v2:16b                      OK
   Gemma3:4b                                  OK
   mistral:7B                                 OK
   devstral:24b                               OK
   deepseek-r1:14b                            OK
   qwen3:30b-a3b                              OK
   codegemma:7b-instruct                      OK
   huihui_ai/dolphin3-abliterated:latest      OK
   HammerAI/mn-mag-mell-r1:latest             OK
   qwen3:14b                                  OK
   gpt-oss:20b                                OK
   qwen3.8:27b                                OK
   'size overflows' after a full 'ollama list': 0 (expected 0)

######## SUMMARY
   - models: 0 metadata errors on 'ollama list'

   Full output: /root/ollama-diag-20261122-154127.log

$ sudo ollama-diag triggers

######## TRIGGERS  2026-11-22 15:41:38
   This test restarts ollama.service and interrupts running chats.
   Continue? [y/N] y

== Baseline: fresh restart
   restarting ollama.service ...
   right after restart                GPU OK    gpu=100% vram=3928MiB 12.6t/s cuda-errors=0

== Trigger: unload and reload the model
   2026-11-22 15:42:29  running: true
   after: unload and reload the model GPU OK    gpu=100% vram=3934MiB 69.7t/s cuda-errors=0

== Trigger: container healthcheck
   2026-11-22 15:42:35  running: podman healthcheck run ollama
   after: container healthcheck       GPU OK    gpu=100% vram=3934MiB 70.9t/s cuda-errors=0

== Trigger: podman exec nvidia-smi -L
   2026-11-22 15:42:41  running: podman exec ollama nvidia-smi -L
   | GPU 0: NVIDIA RTX A2000 12GB (UUID: GPU-6a78e8fc-9ae2-72c5-9dfe-5c9691078cfc)
   after: podman exec nvidia-smi -L   GPU OK    gpu=100% vram=3934MiB 70.7t/s cuda-errors=0

== Trigger: nvidia-ctk cdi generate
   2026-11-22 15:42:46  running: nvidia-ctk cdi generate --output=/run/cdi/nvidia.yaml
   | time="2026-11-22T15:42:47+01:00" level=warning msg="Could not locate nvidia_drv.so: pattern nvidia_drv.so not found"
   | time="2026-11-22T15:42:47+01:00" level=warning msg="Could not locate libglxserver_nvidia.so.620.70.06: pattern libglxserver_nvidia.so.620.70.06 not found"
   | time="2026-11-22T15:42:47+01:00" level=info msg="Generated CDI spec with version 0.8.0"
   after: nvidia-ctk cdi generate     GPU OK    gpu=100% vram=3934MiB 70.2t/s cuda-errors=0

== Trigger: systemctl daemon-reload
   2026-11-22 15:42:52  running: systemctl daemon-reload
   after: systemctl daemon-reload     GPU OK    gpu=100% vram=3934MiB 70.4t/s cuda-errors=0

== Trigger: podman update --cpuset-cpus
   2026-11-22 15:42:58  running: podman update --cpuset-cpus 0,2,4,6,8,10,12,13,14,15,16,17,18,19 ollama
   | 53fb5b00f25c150f8e3ed2b278c811f0675568c237cc72f7e63be08a3b84dedd
   after: podman update --cpuset-cpus NO GPU    gpu=0% vram=8MiB 22.5t/s cuda-errors=1
   restarting ollama.service ...
   after recovery                     GPU OK    gpu=100% vram=3928MiB 12.8t/s cuda-errors=0

== Trigger: stack-healthcheck.service
   2026-11-22 15:43:56  running: systemctl start stack-healthcheck.service
   | Job for stack-healthcheck.service failed because the control process exited with error code.
   | See "systemctl status stack-healthcheck.service" and "journalctl -xeu stack-healthcheck.service" for details.
   after: stack-healthcheck.service   GPU OK    gpu=100% vram=3934MiB 71t/s cuda-errors=0

   materia-sync skipped (WITH_MATERIA=1 includes it; rolls out pending commits)

== Trigger: 120s doing nothing
   2026-11-22 15:44:02  running: sleep 120
   after: 120s doing nothing          GPU OK    gpu=100% vram=3934MiB 70.8t/s cuda-errors=0

######## SUMMARY
   - triggers: right after restart -> GPU OK (12.6 t/s)
   - trigger 'unload and reload the model': GPU keeps working
   - trigger 'container healthcheck': GPU keeps working
   - trigger 'podman exec nvidia-smi -L': GPU keeps working
   - trigger 'nvidia-ctk cdi generate': GPU keeps working
   - trigger 'systemctl daemon-reload': GPU keeps working
   - trigger 'podman update --cpuset-cpus': GPU LOST  <<<<<
   - trigger 'stack-healthcheck.service': GPU keeps working
   - trigger '120s doing nothing': GPU keeps working

   Full output: /root/ollama-diag-20261122-154138.log

$ nvidia-smi dmon -s pucvmet -d 1
# gpu    pwr  gtemp  mtemp     sm    mem    enc    dec    jpg    ofa   mclk   pclk  pviol  tviol     fb   bar1   ccpm  sbecc  dbecc    pci  rxpci  txpci 
# Idx      W      C      C      %      %      %      %      %      %    MHz    MHz      %   bool     MB     MB     MB   errs   errs   errs   MB/s   MB/s 
    0     22     40      -      0      0      0      0      0      0   5701   1372      0      0    112      4      0      -      -      0      0      0 
    0     22     40      -      0      0      0      0      0      0   5701   1200      0      0    112      4      0      -      -      0      0      0 
    0     22     40      -      0      0      0      0      0      0   5701   1200      0      0    112      4      0      -      -      0      0      0 
    0     26     42      -      4      4      0      0      0      0   5701   1897      0      0   8208      4      0      -      -      0      0      0 
    0     32     42      -      0      0      0      0      0      0   5701   1897      0      0   8208      4      0      -      -      0      0      0 
    0     28     41      -      0      0      0      0      0      0   5701   1200      0      0   8208      4      0      -      -      0      0      0 
    0     22     41      -      0      0      0      0      0      0   5701   1200      0      0   8208      4      0      -      -      0      0      0 
    0     22     41      -      0      0      0      0      0      0   5701   1200      0      0   8208      4      0      -      -      0      0      0 
    0     22     41      -      0      0      0      0      0      0   5701   1200      0      0   8208      4      0      -      -      0      0      0 
    0     22     41      -      0      0      0      0      0      0   5701   1200      0      0   8208      4      0      -      -      0      0      0 
    0     22     41      -     99     84      0      0      0      0   5701   1177      0      0   8208      4      0      -      -      0      0      1 
    0     24     41      -      8      4      0      0      0      0   5701   1200      7      0   9248      4      0      -      -      0      0      0 
    0     22     41      -      0      0      0      0      0      0   5701   1200      0      0   9248      4      0      -      -      0      0      0 
    0     22     41      -      0      0      0      0      0      0   5701   1200      0      0   9248      4      0      -      -      0      0      0 
    0     22     41      -      0      0      0      0      0      0   5701   1200      0      0   9248      4      0      -      -      0      0      0 
    0     22     41      -      0      0      0      0      0      0   5701   1200      0      0   9248      4      0      -      -      0      0      0 

$ journalctl -u ollama.service -b --no-pager | grep -E "inference compute|gpu memory|failed to initialize CUDA"A"
Nov 22 15:25:12 fedora ollama[2532]: time=2026-11-22T14:25:12.177Z level=INFO source=types.go:32 msg="inference compute" id=0 filter_id=0 library=CUDA compute=8.6 name=CUDA0 description="NVIDIA RTX A2000 12GB" libdirs=ollama,cuda_v13 driver=13.5 pci_id=0000:01:00.0 type=discrete total="11.6 GiB" available="11.5 GiB"
Nov 22 15:27:10 fedora ollama[2532]: time=2026-11-22T14:27:10.705Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:29:52 fedora ollama[2532]: time=2026-11-22T14:29:52.144Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:30:01 fedora ollama[2532]: time=2026-11-22T14:30:01.043Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:30:43 fedora ollama[2532]: time=2026-11-22T14:30:43.786Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:31:28 fedora ollama[2532]: time=2026-11-22T14:31:28.750Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:31:54 fedora ollama[2532]: time=2026-11-22T14:31:54.674Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:32:14 fedora ollama[2532]: time=2026-11-22T14:32:14.926Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:32:28 fedora ollama[2532]: time=2026-11-22T14:32:28.968Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:32:50 fedora ollama[2532]: time=2026-11-22T14:32:50.654Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:33:20 fedora ollama[2532]: time=2026-11-22T14:33:20.747Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:33:49 fedora ollama[2532]: time=2026-11-22T14:33:49.656Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:34:11 fedora ollama[2532]: time=2026-11-22T14:34:11.750Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:34:30 fedora ollama[2532]: time=2026-11-22T14:34:30.584Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:34:43 fedora ollama[2532]: time=2026-11-22T14:34:43.614Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:35:01 fedora ollama[2532]: time=2026-11-22T14:35:01.079Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:36:03 fedora ollama[2532]: time=2026-11-22T14:36:03.692Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:36:36 fedora ollama[2532]: time=2026-11-22T14:36:36.127Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:37:00 fedora ollama[2532]: time=2026-11-22T14:37:00.883Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:37:19 fedora ollama[2532]: time=2026-11-22T14:37:19.378Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:37:36 fedora ollama[2532]: time=2026-11-22T14:37:36.898Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:38:00 fedora ollama[2532]: time=2026-11-22T14:38:00.840Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:38:33 fedora ollama[2532]: time=2026-11-22T14:38:33.510Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:38:56 fedora ollama[2532]: time=2026-11-22T14:38:56.687Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:41:44 fedora ollama[23607]: time=2026-11-22T14:41:44.416Z level=INFO source=types.go:32 msg="inference compute" id=0 filter_id=0 library=CUDA compute=8.6 name=CUDA0 description="NVIDIA RTX A2000 12GB" libdirs=ollama,cuda_v13 driver=13.5 pci_id=0000:01:00.0 type=discrete total="11.6 GiB" available="11.5 GiB"
Nov 22 15:41:49 fedora ollama[23607]: time=2026-11-22T14:41:49.465Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:42:33 fedora ollama[23607]: time=2026-11-22T14:42:33.802Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:42:39 fedora ollama[23607]: time=2026-11-22T14:42:39.629Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:42:45 fedora ollama[23607]: time=2026-11-22T14:42:45.324Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:42:50 fedora ollama[23607]: time=2026-11-22T14:42:50.960Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:42:56 fedora ollama[23607]: time=2026-11-22T14:42:56.976Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:43:02 fedora ollama[23607]: time=2026-11-22T14:43:02.271Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="8.2 GiB" free="8.8 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:43:02 fedora ollama[23607]: ggml_cuda_init: failed to initialize CUDA: no CUDA-capable device is detected
Nov 22 15:43:09 fedora ollama[25763]: time=2026-11-22T14:43:09.804Z level=INFO source=types.go:32 msg="inference compute" id=0 filter_id=0 library=CUDA compute=8.6 name=CUDA0 description="NVIDIA RTX A2000 12GB" libdirs=ollama,cuda_v13 driver=13.5 pci_id=0000:01:00.0 type=discrete total="11.6 GiB" available="11.5 GiB"
Nov 22 15:43:16 fedora ollama[25763]: time=2026-11-22T14:43:16.819Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:44:00 fedora ollama[25763]: time=2026-11-22T14:44:00.614Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:46:06 fedora ollama[25763]: time=2026-11-22T14:46:06.345Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"
Nov 22 15:51:11 fedora ollama[25763]: time=2026-11-22T14:51:11.026Z level=INFO source=sched.go:665 msg="gpu memory" id=0 library=CUDA available="11.0 GiB" free="11.5 GiB" minimum="457.0 MiB" overhead="128.0 MiB"

$ curl -s "http://127.0.0.1:8112/search?q=fedora+linux&format=json" | jq '.results | length'
39
```
