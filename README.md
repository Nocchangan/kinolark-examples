# Kinolark API Examples

Official quickstart examples for **[Kinolark](https://kinolark.com)** — Seedance 2.5 / 2.0 video generation (with native audio & multi-asset references) and AI image generation API.

- **Website & Studio:** https://kinolark.com
- **API Documentation:** https://kinolark.com/docs.html
- **Pricing:** https://kinolark.com/pricing.html (pay as you go, from $0.036/sec)
- **Live System Status:** https://kinolark.com/status.html
- **Security & Trust:** https://kinolark.com/security.html
- **Support:** support@kinolark.com

---

## Drop-in BytePlus ModelArk Compatibility (`/api/v3`)

Already using BytePlus ModelArk? Switch to Kinolark by changing **two lines** — your base URL and API key:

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

# 1. Create a Seedance 2.5 video generation task
resp = requests.post(
    f"{API_BASE}/contents/generations/tasks",
    headers=headers,
    json={
        "model": "seedance-2-5-flash-720p",
        "content": [
            {
                "type": "text",
                "text": "A cinematic tracking shot of rain falling over neon-lit Tokyo streets at dusk, shallow depth of field, ambient rain audio --duration 5 --ratio 16:9",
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

## Why Developers Use Kinolark

- **Same Price on Web & API:** Pay-as-you-go per second, paid credits never expire.
- **Automatic Refund on Failure:** Failed jobs automatically return frozen credits to your balance.
- **Zero Model Training:** Prompts, reference assets, and outputs are never used to train models.

*Kinolark is an independent API platform and is not affiliated with or endorsed by ByteDance or BytePlus.*
