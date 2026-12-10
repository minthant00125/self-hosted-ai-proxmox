# Self-Hosted Local AI on Proxmox LXC (Ollama + Open WebUI)

A complete, reproducible setup guide for running an on-premise LLM and internal Q&A / RAG workspace on **Proxmox Virtual Environment 9.2.2** inside an unprivileged Ubuntu LXC container (`CT 102`) using **Ollama** and **Open WebUI**.

---

## 1. Server & Container Specifications

| Component | Specification |
| :--- | :--- |
| **Hypervisor** | Proxmox Virtual Environment 9.2.2 (node `pve`) |
| **Container** | Unprivileged Ubuntu LXC (`CT 102`, hostname `admin`) |
| **CPU Allocation** | Up to 48 vCPUs (Dual Xeon E5-2650L v3 class — 24 physical cores / 48 logical threads) |
| **Memory** | 32.00 GiB RAM + 4.00 GiB Swap |
| **Boot Disk** | 40.00 GiB |
| **LLM Runtime** | Ollama (`0.0.0.0:11434` on internal LAN) |
| **Web Interface** | Open WebUI (Docker on port `3000`) |

---

## 2. Ollama Systemd Configuration

Configure Ollama to listen on the internal LAN, keep the active model resident in RAM for 24 hours to eliminate cold-start delays, and restrict concurrency to 1 request at a time to prevent CPU/RAM thrashing:

```bash
mkdir -p /etc/systemd/system/ollama.service.d

cat <<EOF> /etc/systemd/system/ollama.service.d/override.conf
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
Environment="OLLAMA_MAX_LOADED_MODELS=1"
Environment="OLLAMA_NUM_PARALLEL=1"
Environment="OLLAMA_KEEP_ALIVE=24h"
EOF

systemctl daemon-reload
systemctl restart ollama
