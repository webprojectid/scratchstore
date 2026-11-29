# ScratchAgent Store — OpenAI-Compatible AI Token Gateway

Website & Portal: **https://scratchagent.store**  
Bot Telegram Resmi: **[@ScratchAgent_Bot](https://t.me/ScratchAgent_Bot)**  
Base URL API: **`https://scratchagent.store/v1`**

---

## Fitur Utama
- **Satu API Key (`sk-sa-...`) untuk 35+ Model AI** (Claude, GPT, DeepSeek, GLM, Kimi, Qwen, Grok, Mistral).
- **Pembayaran QRIS Instan 24/7** — Beli langsung di [scratchagent.store](https://scratchagent.store/#pricing) atau via [@ScratchAgent_Bot](https://t.me/ScratchAgent_Bot), API Key aktif detik itu juga.
- **Dashboard Pengguna Real-Time** — Pantau sisa kuota token, pemakaian per model, masa aktif, dan top-up kuota tanpa ganti API Key di [scratchagent.store/#dashboard](https://scratchagent.store/#dashboard).
- **100% OpenAI-Compatible** — Langsung jalan di Cursor, VS Code (Cline / Roo Code / Continue), 9Router, n8n, LobeChat, dan OpenAI SDK.

---

## Quickstart

### cURL
```bash
curl https://scratchagent.store/v1/chat/completions \
  -H "Authorization: Bearer sk-sa-YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-sonnet-4.5",
    "messages": [{"role": "user", "content": "Halo ScratchAgent!"}]
  }'
```

### Python (OpenAI SDK)
```python
from openai import OpenAI

client = OpenAI(
    api_key="sk-sa-YOUR_API_KEY",
    base_url="https://scratchagent.store/v1",
)

res = client.chat.completions.create(
    model="claude-sonnet-4.5",
    messages=[{"role": "user", "content": "Halo ScratchAgent!"}],
)
print(res.choices[0].message.content)
```
