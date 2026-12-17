<div align="center">
<img alt="FacePlugin" src="https://raw.githubusercontent.com/Faceplugin-ltd/faceplugin-assets/main/brand/logo.png" width="400"/>
</div>

#### 🌐 Company Site - [Here](https://faceplugin.com)
#### 🤗 Hugging Face - [Here](https://huggingface.co/FacePlugin-Ltd)
#### 🛟 Help Center - [Here](https://doc.faceplugin.com)
#### 🐳 Docker Hub - [Here](https://hub.docker.com/r/faceplugin/face-deepfake)

# FacePlugin Face Deepfake Detection — Docker

Whole-frame deepfake score. The library is the **Face Liveness SDK** (`libFaceLivenessSDK.so`). This app does not run a liveness check. On Windows, use [FaceDeepfakeDetection-Windows](https://github.com/Faceplugin-ltd/FaceDeepfakeDetection-Windows).

Jump: [Quick start](#quick-start) · [Get the runtime](#get-the-runtime) · [Start the API](#start-the-api) · [SDK License](#sdk-license) · [Try it](#try-it)

## Quick start

- [ ] **Docker (recommended):** `docker pull faceplugin/face-deepfake:latest`, then `docker run` — [Start the API](#option-a--docker)
- [ ] **Or native Linux:** download `runtime.zip` from [Releases](https://github.com/Faceplugin-ltd/FaceDeepfakeDetection-Docker/releases/tag/latest) and extract it into `lib/cpu/`, then `python3 app.py` — [Get the runtime](#get-the-runtime)
- [ ] Confirm it is running: `curl -s http://127.0.0.1:8095/api/health`
- [ ] Activate a **Liveness only** or **Recognition + Liveness** key
- [ ] Try `POST /api/deepfake`, or the Gradio demo on **9095** (`python3 demo.py`)

## Introduction

Face Deepfake answers one question about one photo: *is this frame a deepfake?* The score covers the whole frame. A face does not have to be present. `fake` is true when `fake_score` is strictly above `0.5`.

The process loads the Face Liveness SDK. `det.fpx` loads at init. `deepfake.fpx` loads on the first deepfake call.

Presentation-attack liveness (print, screen, mask) is [Face Liveness Detection](https://github.com/Faceplugin-ltd/FaceLivenessDetection-Docker) on port **8093**, not this app.

### Main Functionalities

| Feature | API |
| ------- | --- |
| **Deepfake** — whole-frame score. A face is not required. Fake when `fake_score` is strictly above 0.5 | `POST /api/deepfake` · `sdk.deepfake` |
| Health / machine code / activate / license | `GET /api/health` · `GET /api/machinecode` · `POST /api/activate` · `GET /api/licenseStatus` |
| Which runtime is loaded | `GET /api/backend` |

`POST /api/check_deepfake` is an alias of `/api/deepfake`.

### Product List

| Platform | Repository |
| -------- | ---------- |
| Windows | [FaceDeepfakeDetection-Windows](https://github.com/Faceplugin-ltd/FaceDeepfakeDetection-Windows) |
| **Docker** | **[Docker Hub](https://hub.docker.com/r/faceplugin/face-deepfake)** · **[FaceDeepfakeDetection-Docker](https://github.com/Faceplugin-ltd/FaceDeepfakeDetection-Docker)** **(this repo)** |

## Get the runtime

**Docker users can skip this**: the runtime is already inside the image.

For a native run, or a local `docker compose up --build`, `lib/cpu/` is empty on GitHub because the native libraries and the model are too large. This product is **CPU-only** — there is no `gpu/` package. A local build copies `lib/cpu/` into the image, so fill that folder first.

**[Download the runtime from Releases](https://github.com/Faceplugin-ltd/FaceDeepfakeDetection-Docker/releases/tag/latest)**

The release holds one archive, **`runtime.zip`**.

1. Clone the repo (if you have not already):

```bash
git clone https://github.com/Faceplugin-ltd/FaceDeepfakeDetection-Docker.git
cd FaceDeepfakeDetection-Docker
```

2. Open the release page above and download **`runtime.zip`**.
3. Extract it and place the files **directly** in `lib/cpu/`, not in a subfolder.

```text
FaceDeepfakeDetection-Docker/
└── lib/cpu/
        ├── libFaceLivenessSDK.so
        ├── libonnxruntime.so
        ├── libonnxruntime_providers_shared.so
        └── fpmodels/
                ├── det.fpx
                └── deepfake.fpx
```

`det.fpx` loads at init. `deepfake.fpx` loads on the first deepfake call.

Move the extracted files up if the archive nests them, so you do not end up with `lib/cpu/SomeFolder/libFaceLivenessSDK.so`.

## Start the API

You do **not** need a license to start the API. The server prints your machine code on startup.

### Option A — Docker

```bash
sudo docker pull faceplugin/face-deepfake:latest

sudo docker run -d --name faceplugin-face-deepfake \
  --shm-size=2gb --privileged \
  -p 8095:8095 \
  -v /etc/machine-id:/etc/machine-id:ro \
  faceplugin/face-deepfake:latest

sudo docker logs -f faceplugin-face-deepfake
# Look for the machine code line in the logs
```

**All three flags are mandatory.** `python3 app.py` checks them inside the container before it starts anything, and exits with an error if any is missing:

| Flag | What is checked |
| ---- | --------------- |
| `-v /etc/machine-id:/etc/machine-id:ro` | `/etc/machine-id` must be a mountpoint — otherwise the license binds to the container's own id, not the host's |
| `--shm-size=2gb` | `/dev/shm` must be at least ~1.9 GB |
| `--privileged` | `CAP_SYS_ADMIN` must be set in the container's effective capabilities |

So the image expects a **Linux host** — or a Linux VM — that can supply a real `/etc/machine-id`. On Docker Desktop for macOS or Windows there is no host `/etc/machine-id` to bind, and dropping the mount does not help: the container then fails the check and stops. Run it on a Linux host, or inside a Linux VM you control.

The repository also ships a [`docker-compose.yml`](docker-compose.yml) and a [`Dockerfile`](Dockerfile) if you prefer Compose or your own build. A local build needs `lib/cpu/` filled first — see [Get the runtime](#get-the-runtime). The compose file tags `faceplugin/face-deepfake:local` and publishes **8095**.

### Option B — Native Linux

```bash
python3 -m pip install -r requirements.txt
python3 app.py
```

API: **http://127.0.0.1:8095**.

## SDK License

This product uses the Face Liveness license bit. A key labelled **Liveness only** (level 1) or **Recognition + Liveness** (level 2 or higher) unlocks `/api/deepfake`. A **Recognition only** key (level 0) does not.

```bash
curl -s -X POST http://127.0.0.1:8095/api/activate \
  -H "Content-Type: text/plain" \
  --data-binary @license.txt
```

## Try it

```bash
curl -s -X POST http://127.0.0.1:8095/api/deepfake \
  -H "Content-Type: application/json" \
  -d '{"image":"<base64-jpeg>"}'

curl -s -X POST http://127.0.0.1:8095/api/deepfake -F "image=@frame.jpg"
```

```json
{ "success": true, "code": 0, "message": "OK",
  "data": { "fake_score": 0.999991, "fake": true, "threshold": 0.5 } }
```

`fake` is true when `fake_score` is strictly above `0.5`. A missing or undecodable image returns `Image not suitable`.

### Gradio

```bash
python3 -m pip install -r requirements-demo.txt
python3 demo.py
```

Open **http://127.0.0.1:9095**. The API must already be running on **8095**.

### Postman

Import [`postman/FaceDeepfake-API.postman_collection.json`](postman/FaceDeepfake-API.postman_collection.json). `baseUrl` is `http://127.0.0.1:8095`.

## About SDK

[`sdk.py`](sdk.py) binds `FaceSDK_deepfake_all`.

```python
import sdk

sdk.activate("license.txt")
sdk.init_sdk()
print(sdk.deepfake(base64_image))   # JSON string
```

HTTP endpoints: `/api/health`, `/api/machinecode`, `/api/licenseStatus`, `/api/backend`, `/api/activate`, `/api/deepfake`, `/api/check_deepfake`.

## Contact

<div align="left">
<a target="_blank" href="mailto:info@faceplugin.com"><img src="https://img.shields.io/badge/email-info@faceplugin.com-blue.svg?logo=gmail" alt="faceplugin.com"></a>&emsp;
<a target="_blank" href="https://t.me/FacePluginSupport"><img src="https://img.shields.io/badge/telegram-@FacePluginSupport-blue.svg?logo=telegram" alt="Telegram @FacePluginSupport"></a>&emsp;
<a target="_blank" href="https://wa.me/+14692784822"><img src="https://img.shields.io/badge/whatsapp-faceplugin-blue.svg?logo=whatsapp" alt="faceplugin.com"></a>
</div>
