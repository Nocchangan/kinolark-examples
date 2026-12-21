# Kinolark — Reliable High-Volume Upstream API for 44 AI Video & Image Models

**Built as a rock-solid, volume-ready upstream infrastructure partner for AI startups, SaaS apps, and production studios.**

Access **26 Video models & 18 Image models** — **Seedance 2.6 / 2.5 / 2.0, HappyWan, MAGI-2, GPT Image 2.6 / 2.5, Nano Banana Pro / 3.0 / 2.1, and Seedream 5.5** — through one dependable endpoint with **high concurrency, pooled team-tier volume pricing (up to 60% off retail), and zero monthly lock-in**.

- **Website & Web Studio:** https://kinolark.com
- **Full Pricing Table:** https://kinolark.com/pricing.html
- **API Docs:** https://kinolark.com/docs.html
- **Live System Status:** https://kinolark.com/status.html
- **Security & Trust:** https://kinolark.com/security.html
- **Enterprise & High-Volume Support:** support@kinolark.com

---

## Why Startups & Production Teams Choose Kinolark as Their Upstream Provider

Running a commercial AI video/image product requires **two things**: rock-solid uptime under load and unit economics that actually scale.

- **Built for High-Volume Production:** Multi-node pooled upstream capacity engineered for sustained throughput, high concurrency, and consistent completion rates — no fragile single-account bottlenecks.
- **Volume & Team-Tier Unit Economics:** We operate on pooled enterprise/team-tier volume capacity and pass wholesale pricing directly to builders — up to **60% below standard retail rates**, plus up to **+50% bonus credits** on volume top-ups.
- **Scale Concurrency On Demand:** Start pay-as-you-go with zero monthly minimums, and expand dedicated concurrency slots instantly as your user traffic grows (contact `support@kinolark.com` for custom enterprise throughput).
- **One Unified API Key, 44 Models:** Route across Seedance 2.6/2.5/2.0, HappyWan, MAGI-2, GPT Image 2.6/2.5, Nano Banana Pro/3.0, and Seedream 5.5 from one ledger — paid credits **never expire**.
- **Production Safety Guarantees:** Automatic credit refunds on any failed task, webhook callbacks (`callback_url`), TLS 1.3 transport security, and strict **zero training on customer data**.

---

## All 44 Live Models & Team-Tier Pricing

### Video Generation Models (26 Endpoints)

| Model Family | Tiers & Resolutions | Max Length | Team-Tier Rate |
|---|---|---|---|
| **Seedance 2.6** | Flash (720p, 1080p) · Pro (720p, 1080p, 4K) | up to 30s | from **$0.055/s** |
| **Seedance 2.5** *(native audio)* | Flash (480p, 720p) · Pro (480p, 720p, 1080p, 4K) | up to 30s | from **$0.040/s** |
| **Seedance 2.0** | Mini (480p, 720p) · Fast (480p, 720p) · Pro (480p, 720p, 1080p, 4K) | up to 15s | from **$0.022/s** *(Pro 720p $0.097/s vs $0.20 retail)* |
| **HappyWan & HappyWan Prime** | Standard & Prime (480p, 720p, 1080p) | up to **45s** | from **$0.034/s** |
| **MAGI-2** | 1080p | up to 30s | **$0.040/s** |

### Image Generation Models (18 Endpoints)

| Model Family | Resolutions | Max Reference Images | Team-Tier Rate |
|---|---|---|---|
| **Seedream 5.5** | 1.5K · 2K · 3K | up to 10 refs | from **$0.030 / image** |
| **GPT Image 2.5** | 1K · 2K · 4K | up to 16 refs | from **$0.036 / image** |
| **GPT Image 2.6** | 1K · 2K · 4K | up to 16 refs | from **$0.081 / image** |
| **Nano Banana 2.1 & 3.0** | 1K · 2K · 4K | up to 10 refs | from **$0.060 / image** |
| **Nano Banana Pro** | 1K · 2K · 4K | up to 10 refs | from **$0.133 / image** |

*(Live catalog & pricing endpoint: `GET https://kinolark.com/v1/billing/config` · Full pricing: https://kinolark.com/pricing.html)*

---

## Quickstart 1: Video Generation (2-Line BytePlus ModelArk `/api/v3` Drop-in)

Already integrated with BytePlus ModelArk? Keep your existing pipeline — swap **2 lines** (base URL + API key):

```python
import os, time, requests

API_BASE = "https://api.kinolark.com/api/v3"
API_KEY = os.environ["KINOLARK_API_KEY"]
HEADERS = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}

resp = requests.post(
    f"{API_BASE}/contents/generations/tasks",
    headers=HEADERS,
    json={
        "model": "seedance-2-5-flash-720p",
        "content": [
            {
                "type": "text",
                "text": "Cinematic tracking shot of rain over neon-lit city streets at dusk, shallow depth of field, ambient rain audio --duration 5 --ratio 16:9",
            }
        ],
    },
    timeout=30,
)
resp.raise_for_status()
task_id = resp.json()["id"]

while True:
    data = requests.get(f"{API_BASE}/contents/generations/tasks/{task_id}", headers=HEADERS, timeout=30).json()
    if data.get("status") == "succeeded":
        print("Video URL:", data["content"]["video_url"])
        break
    if data.get("status") in ("failed", "canceled"):
        raise RuntimeError(data)
    time.sleep(5)
```

---

## Quickstart 2: Image Generation (`GPT Image 2.6`, `Nano Banana Pro`, `Seedream 5.5`)

```bash
curl -sS -X POST "https://api.kinolark.com/v1/images/generations" \
  -H "Authorization: Bearer $KINOLARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "image-nbpro-2K",
    "prompt": "Minimalist studio product shot of a brushed titanium espresso machine on warm limestone, soft directional key light"
  }'
```

---

## Quickstart 3: Production Native Video API (`/v1/videos`, Webhook Ready)

```javascript
const API_KEY = process.env.KINOLARK_API_KEY;

const res = await fetch("https://api.kinolark.com/v1/videos", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "video-happywan-720p", // or video-pro-2.6-1080p, magi-2-1080p, etc.
    prompt: "Golden hour aerial shot gliding over misty coastal cliffs, cinematic film look",
    duration: 5,
    aspect_ratio: "16:9",
    callback_url: "https://your-app.com/webhooks/kinolark",
  }),
});
const task = await res.json();
console.log("Submitted task:", task);
```

---

## Need Dedicated Enterprise Volume or Custom Concurrency?

Building a high-traffic video app, agency pipeline, or commercial platform? Reach out to **support@kinolark.com** — our team responds within 24 hours with dedicated concurrency tiers and volume credit bonuses.

*Note: This repository contains public client integration examples only (zero server code or user data). Kinolark is an independent API infrastructure provider and is not affiliated with or endorsed by ByteDance, BytePlus, OpenAI, or Google.*
