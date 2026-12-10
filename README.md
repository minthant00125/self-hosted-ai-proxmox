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
```

---

## 3. Fast Non-Thinking Model Profile (`qwen3.5-fast`)

For general office Q&A and document lookups, create a custom model profile with a `16384` context window and disable thinking mode (`--think=false`) so the model answers immediately instead of spending minutes generating hidden reasoning tokens:

```bash
cat <<EOF> Modelfile
FROM qwen3.5:9b
PARAMETER num_ctx 16384
EOF

ollama create qwen3.5-fast -f Modelfile
ollama run qwen3.5-fast --think=false "Explain BGP in 3 short bullet points." --verbose
```

---

## 4. CPU Tuning & Benchmark Notes (Dual Xeon E5-2650L v3)

On CPU-only dual-socket Xeon E5 v3 servers (24 physical cores / 48 logical threads, DDR4 memory), token generation (`eval rate`) is bounded by memory bandwidth, NUMA cross-socket latency, and hyper-threading contention:

- **Hyper-Threading vs. Physical Cores:** Running across all 48 logical threads introduces hyper-threading contention and cross-socket QPI traffic (`~6.57 tokens/s` on `qwen3.5-fast`), whereas staying closer to the 24 physical core count reduces contention (`~7.92 tokens/s`).
- **Warm vs. Cold Start:** Restarting `ollama` unloads the 6.6 GB model from RAM (`~10s` initial `load duration`). Keeping `OLLAMA_KEEP_ALIVE=24h` ensures subsequent prompts execute immediately.
- **Verification Commands:**
  ```bash
  nproc
  ollama list
  ollama ps
  journalctl -u ollama -n 50 --no-pager | grep -E "n_threads|num_thread|threads"
  ```

---

## 5. Open WebUI Deployment & Optimization

### Docker Compose (`docker-compose.yml`)
```yaml
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    restart: unless-stopped
    ports:
      - "3000:8080"
    extra_hosts:
      - "host.docker.internal:host-gateway"
    environment:
      - OLLAMA_BASE_URL=[http://host.docker.internal:11434](http://host.docker.internal:11434)
    volumes:
      - open-webui:/app/backend/data

volumes:
  open-webui:
```

### Recommended Open WebUI Settings
1. **Connections (`Admin Panel -> Settings -> Connections`):** Point Ollama API to `http://<LXC_LAN_IP>:11434` (or `http://host.docker.internal:11434`).
2. **Model Params (`Workspace -> Models`):** Select `qwen3.5-fast:latest` and set **Think** to `False`.
3. **Sub-Agents (`Admin Panel -> Settings -> Sub-agents`):** Keep **Disabled**. With `OLLAMA_NUM_PARALLEL=1` on a CPU-only server, sub-agents queue multiple extra LLM calls serially and slow down responses.
4. **Documents / RAG (`Admin Panel -> Settings -> Documents`):** Increase **Embedding Batch Size** above `1` for faster document indexing, and ensure uploaded Burmese/English files use **Unicode** encoding.

---

## 6. Burmese Language & Custom Web Integration

- **Burmese Support:** `Qwen3.5` supports Burmese Unicode out of the box. Set a system prompt instructing the assistant to reply in clean Burmese Unicode (Pyidaungsu / Myanmar3 standard) and upload Unicode PDF/DOCX reference files to Open WebUI's **Knowledge** tab.
- **Custom Domain Fine-Tuning:** Because full LLM training is impractical on CPU-only hardware, custom Burmese Q&A datasets (JSONL) can be LoRA fine-tuned on a free GPU notebook (e.g., Google Colab + Unsloth), exported as `.gguf`, and imported into Ollama via `FROM ./custom-model.gguf`.
- **Standalone Internal Web Chat (`chat.html`):**
  ```html
  <!DOCTYPE html>
  <html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Internal AI Assistant</title>
    <style>
      body { font-family: system-ui, sans-serif; max-width: 720px; margin: 2rem auto; padding: 0 1rem; }
      #log { border: 1px solid #ccc; border-radius: 8px; padding: 1rem; height: 400px; overflow-y: auto; margin-bottom: 1rem; white-space: pre-wrap; }
      form { display: flex; gap: 0.5rem; }
      input { flex: 1; padding: 0.6rem; font-size: 1rem; }
      button { padding: 0.6rem 1.2rem; font-size: 1rem; cursor: pointer; }
    </style>
  </head>
  <body>
    <h2>Internal AI Assistant</h2>
    <div id="log"></div>
    <form id="chat-form">
      <input id="prompt" type="text" placeholder="Ask a question (English or မြန်မာ)..." required />
      <button type="submit">Send</button>
    </form>
    <script>
      const OLLAMA_URL = "http://<LXC_LAN_IP>:11434/api/chat";
      const log = document.getElementById("log");
      const form = document.getElementById("chat-form");
      const input = document.getElementById("prompt");
      const messages = [];

      form.addEventListener("submit", async (e) => {
        e.preventDefault();
        const content = input.value.trim();
        if (!content) return;
        input.value = "";
        messages.push({ role: "user", content });
        log.innerHTML += `<div><b>You:</b> ${content}</div>`;
        const replyEl = document.createElement("div");
        replyEl.innerHTML = "<b>AI:</b> Thinking...";
        log.appendChild(replyEl);

        const res = await fetch(OLLAMA_URL, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ model: "qwen3.5-fast:latest", messages, stream: false, think: false })
        });
        const data = await res.json();
        const reply = data?.message?.content ?? "(No response)";
        messages.push({ role: "assistant", content: reply });
        replyEl.innerHTML = `<b>AI:</b> ${reply}`;
      });
    </script>
  </body>
  </html>
  ```
