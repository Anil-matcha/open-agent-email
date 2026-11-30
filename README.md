# Seedance 3.0 API (Seedance 3 API) & Seedance 3.0 Spicy API — Python SDK and Developer Guide

[![Powered by MuAPI](https://img.shields.io/badge/Powered%20by-MuAPI-6366f1?style=flat-square)](https://muapi.ai)
[![GitHub stars](https://img.shields.io/github/stars/Anil-matcha/Seedance-3-API.svg)](https://github.com/Anil-matcha/Seedance-3-API/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Seedance 3.0 API (Seedance 3 API) project for AI video generation through MuAPI, following the simple workflow of [Seedance-2-API](https://github.com/Anil-matcha/Seedance-2-API). Also tracks **Seedance 3.0 Spicy** (uncensored, relaxed-moderation) availability and how to get a **Seedance 3.0 API key**.

> Generate Seedance 3.0 video from text, images, and reference media with one MuAPI key. Create a key at [muapi.ai/access-keys](https://muapi.ai/access-keys) and try the model at [muapi.ai/seedance-3](https://muapi.ai/seedance-3).

## Related Projects

- [Seedance-2.5-Spicy-API](https://github.com/Anil-matcha/Seedance-2.5-Spicy-API) — relaxed-moderation (Spicy) Seedance available today.
- [Seedance-2-Spicy-API](https://github.com/Anil-matcha/Seedance-2-Spicy-API) — relaxed-moderation Seedance 2 and 2 Mini.
- [Spicy-AI-Video-Generator-API](https://github.com/Anil-matcha/Spicy-AI-Video-Generator-API) — compare spicy video endpoints.
- [Seedance 3 API on MuAPI](https://muapi.ai/seedance-3) — MuAPI landing page and integration updates.
- [MuAPI video generation guide](https://muapi.ai/docs/video-generation) — Shared asynchronous video-generation workflow.
- [MuAPI API keys](https://muapi.ai/access-keys) — Create and manage API keys.
- [Seedance-2-API](https://github.com/Anil-matcha/Seedance-2-API) — Python SDK, MCP server, and runnable examples for Seedance 2.x.
- [awesome-seedance-2.5-api-prompts](https://github.com/Anil-matcha/awesome-seedance-2.5-api-prompts) — Seedance 2.5 API guide and prompt examples.
- [awesome-seedance-3-api-prompts](https://github.com/SamurAIGPT/awesome-seedance-3-api-prompts) — Seedance 3 prompt library and integration status.
- [awesome-ai-video-models](https://github.com/Anil-matcha/awesome-ai-video-models) — Video model and API comparison hub.
- [n8n-nodes-seedance2](https://github.com/Anil-matcha/n8n-nodes-seedance2) — Seedance generation nodes for n8n.
- [seedance-2-mcp](https://github.com/Anil-matcha/seedance-2-mcp) — MCP tools for Seedance 2 generation.

## 🚀 Seedance 3.0 API (Seedance 3 API)

Seedance 3.0 uses the same asynchronous submit-and-poll workflow as every MuAPI video model:

- **Text-to-Video** (`seedance-3-text-to-video`) — create video from a natural-language prompt
- **Image-to-Video** (`seedance-3-image-to-video`) — animate a still image with a prompt
- **Reference-to-Video** (`seedance-3-reference-to-video`) — guide scenes with image, video, and audio references (`images_list`, `videos_list`, `audios_list`)
- **Async generation** — submit a task, poll for completion, and retrieve the result URL
- **Python and MCP** — use generation from scripts and AI assistants

## ❓ Seedance 3.0 API FAQ

**What is Seedance 3.0 (Seedance 3)?** Seedance 3.0, also written Seedance 3, is ByteDance's Seedance video model generation, accessed here through the MuAPI API for text-to-video, image-to-video, and reference-to-video.

**Is the Seedance 3.0 API available?** Yes. Seedance 3 is available through MuAPI. See the [Seedance 3 page](https://muapi.ai/seedance-3).

**How do I get a Seedance 3.0 API key?** Create a MuAPI account key at [muapi.ai/access-keys](https://muapi.ai/access-keys) and send it as the `x-api-key` header.

**Is there a Seedance 3.0 Spicy (uncensored) API?** "Spicy" is MuAPI's relaxed-moderation tier. Relaxed-moderation Seedance is available via [Seedance 2.5 Spicy](https://github.com/Anil-matcha/Seedance-2.5-Spicy-API) and [Seedance 2 Spicy](https://github.com/Anil-matcha/Seedance-2-Spicy-API).

> ⚠️ **Content policy notice**: "Spicy" means reduced automated content-safety filtering, not an anything-goes endpoint. Output must still comply with MuAPI's and the underlying provider's terms and applicable law. Do not generate content involving minors, non-consensual imagery, or other prohibited material.

## 🛠 Installation

```bash
git clone https://github.com/Anil-matcha/Seedance-3-API.git
cd Seedance-3-API
```

## 🔑 Quick start

```python
import os, time, requests

BASE = "https://api.muapi.ai/api/v1"
HEADERS = {"x-api-key": os.environ["MUAPI_API_KEY"], "Content-Type": "application/json"}

# 1. Submit
r = requests.post(f"{BASE}/seedance-3-text-to-video", headers=HEADERS, json={
    "prompt": "A cinematic tracking shot through a city park after rain, soft cloudy light, smooth camera movement",
    "resolution": "1080p",
    "duration": 5,
    "aspect_ratio": "16:9",
})
request_id = r.json()["request_id"]

# 2. Poll until done
while True:
    res = requests.get(f"{BASE}/predictions/{request_id}/result", headers=HEADERS).json()
    if res["status"] in ("completed", "failed"):
        break
    time.sleep(5)

print(res["outputs"][0])
```

For image-to-video, post to `seedance-3-image-to-video` and add `image_url`. For reference-to-video, post to `seedance-3-reference-to-video` with `images_list`, `videos_list`, and `audios_list`. See the [MuAPI video generation guide](https://muapi.ai/docs/video-generation) for the full workflow.

<sub>Keywords: Seedance 3.0, Seedance 3, Seedance 3.0 API, Seedance 3 API, Seedance 3.0 python, Seedance 3.0 MCP, Seedance 3.0 API key, Seedance 3.0 Spicy, Seedance 3.0 Spicy API, uncensored Seedance 3.0, Seedance 3.0 text to video, Seedance 3.0 image to video.</sub>

## License

MIT. See [LICENSE](LICENSE).
