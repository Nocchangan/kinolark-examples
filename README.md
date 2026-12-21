# Kinolark — Team-Tier Pricing for Seedance 2.5 & 2.0 Video API

**Get enterprise / team-tier Seedance video API rates — up to 60% below official list prices — with pay-as-you-go billing and zero monthly commitment.**

- **Website & Web Studio:** https://kinolark.com
- **Live Pricing Table:** https://kinolark.com/pricing.html
- **API Docs:** https://kinolark.com/docs.html
- **System Status:** https://kinolark.com/status.html
- **Security & Privacy:** https://kinolark.com/security.html
- **Support:** support@kinolark.com

---

## Why Is Kinolark Up to 60% Cheaper?

Solo developers and lean teams normally pay full retail API rates or face steep enterprise minimums. **Kinolark pools high-volume team-tier capacity and passes the wholesale savings directly to you:**

- **Team-tier per-second rates:** Seedance 2.0 Mini from **$0.022/s**, Seedance 2.0 Fast from **$0.036/s**, Seedance 2.5 Flash 720p at **$0.055/s**, Seedance 2.0 Pro 720p at **$0.097/s** (vs $0.20/s standard retail).
- **Zero monthly minimums:** Pure pay-as-you-go credits that **never expire** (plus up to **+50% bonus credits** on volume top-ups).
- **Same low price on Web & API:** Test prompts in the browser studio, then ship straight to production via API.
- **Auto-refund on failures:** Failed jobs automatically return frozen credits to your balance.
- **Zero model training:** Your prompts, reference media, and generated videos are never used to train models.

---

## 2-Line Drop-in Switch from BytePlus ModelArk (`/api/v3`)

Already integrated with BytePlus ModelArk? Keep your existing payload — just swap the **base URL** and **API key**:

```python
import os
import time
import requests

API_BASE = "https://api.kinolark.com/api/v3"
API_KEY = os.environ["KINOLARK_API_KEY"]

headers = {
    "Authorization": f"Bearer {API_KEY}",
    "Content-Type": "application/json",
}

# 1. Create a Seedance 2.5 video generation task (native audio supported)
resp = requests.post(
    f"{API_BASE}/contents/generations/tasks",
    headers=headers,
    json={
        "model": "seedance-2-5-flash-720p",
        "content": [
            {
                "type": "text",
                "text": "Cinematic tracking shot of rain falling over neon-lit city streets at dusk, shallow depth of field, ambient rain audio --duration 5 --ratio 16:9",
            }
        ],
    },
    timeout=30,
)
resp.raise_for_status()
task_id = resp.json()["id"]
print("Created task:", task_id)

# 2. Poll until complete
while True:
    poll = requests.get(
        f"{API_BASE}/contents/generations/tasks/{task_id}",
        headers=headers,
        timeout=30,
    )
    poll.raise_for_status()
    data = poll.json()
    status = data.get("status")
    print("Status:", status)
    if status == "succeeded":
        print("Video URL:", data["content"]["video_url"])
        break
    if status in ("failed", "canceled"):
        raise RuntimeError(f"Generation failed: {data}")
    time.sleep(5)
```

---

## Node.js Quickstart (`fetch`)

```javascript
const API_BASE = "https://api.kinolark.com/api/v3";
const API_KEY = process.env.KINOLARK_API_KEY;

async function generateVideo() {
  const createRes = await fetch(`${API_BASE}/contents/generations/tasks`, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${API_KEY}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      model: "seedance-2-5-flash-720p",
      content: [
        {
          type: "text",
          text: "Golden hour drone shot gliding over misty coastal cliffs, cinematic color grade --duration 5 --ratio 16:9",
        },
      ],
    }),
  });

  if (!createRes.ok) throw new Error(await createRes.text());
  const { id } = await createRes.json();
  console.log("Task ID:", id);

  while (true) {
    const pollRes = await fetch(`${API_BASE}/contents/generations/tasks/${id}`, {
      headers: { Authorization: `Bearer ${API_KEY}` },
    });
    const task = await pollRes.json();
    console.log("Status:", task.status);
    if (task.status === "succeeded") {
      console.log("Video URL:", task.content.video_url);
      return task.content.video_url;
    }
    if (task.status === "failed" || task.status === "canceled") {
      throw new Error(JSON.stringify(task));
    }
    await new Promise((r) => setTimeout(r, 5000));
  }
}

generateVideo().catch(console.error);
```

---

## cURL Quickstart

```bash
# Submit task
curl -sS -X POST "https://api.kinolark.com/api/v3/contents/generations/tasks" \
  -H "Authorization: Bearer $KINOLARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "seedance-2-5-flash-720p",
    "content": [
      {
        "type": "text",
        "text": "Macro slow-motion shot of espresso pouring into a clear glass cup --duration 5 --ratio 16:9"
      }
    ]
  }'

# Poll result
curl -sS "https://api.kinolark.com/api/v3/contents/generations/tasks/<TASK_ID>" \
  -H "Authorization: Bearer $KINOLARK_API_KEY"
```

---

*Note: This repository contains public client integration examples only. Kinolark is an independent API service provider and is not affiliated with or endorsed by ByteDance or BytePlus.*
