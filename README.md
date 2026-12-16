<div align="center">
<img alt="FacePlugin" src="https://raw.githubusercontent.com/Faceplugin-ltd/faceplugin-assets/main/brand/logo.png" width="400"/>
</div>

#### 🌐 Company Site - [Here](https://faceplugin.com)
#### 🤗 Hugging Face - [Here](https://huggingface.co/FacePlugin-Ltd)
#### 🛟 Help Center - [Here](https://doc.faceplugin.com)

# FacePlugin Face Deepfake — Linux

Whole-frame deepfake score. The library is the **Face Liveness SDK** (`libFaceLivenessSDK.so`). This app does not run a liveness check.

Jump: [Quick start](#quick-start) · [Get the runtime](#get-the-runtime) · [Start the API](#start-the-api) · [SDK License](#sdk-license) · [Try it](#try-it)

## Quick start

- [ ] Put the Face Liveness CPU runtime in `lib/cpu/`, including `fpmodels/deepfake.fpx` — [Get the runtime](#get-the-runtime)
- [ ] Start the API: `python3 app.py`, or `docker compose up --build`
- [ ] Confirm it is running: `curl -s http://127.0.0.1:8095/api/health`
- [ ] Activate a **Liveness only** or **Recognition + Liveness** key
- [ ] Try `POST /api/deepfake`, or the Gradio demo on **9095** (`python3 demo.py`)

## Introduction

Face Deepfake answers one question about one photo: *is this frame a deepfake?* The score covers the whole frame. A face does not have to be present. `fake` is true when `fake_score` is strictly above `0.5`.

The process loads the Face Liveness SDK. `initSDK` still loads `det.fpx`, `lmk.fpx`, and `live.fpx`. `deepfake.fpx` loads on the first deepfake call.

Presentation-attack liveness (print, screen, mask) is [Face Liveness Detection](https://github.com/Faceplugin-ltd/FaceLivenessDetection-Docker) on port **8093**, not this app.

### Main Functionalities

| Feature | API |
| ------- | --- |
| **Deepfake** — whole-frame score. A face is not required. Fake when `fake_score` is strictly above 0.5 | `POST /api/deepfake` · `sdk.deepfake` |
| Health / machine code / activate / license | `GET /api/health` · `GET /api/machinecode` · `POST /api/activate` · `GET /api/licenseStatus` |
| Which runtime is loaded | `GET /api/backend` |

`POST /api/check_deepfake` is an alias of `/api/deepfake`.

## Get the runtime

Download the Face Liveness CPU runtime and extract it into `lib/cpu/`. Add `fpmodels/deepfake.fpx` beside the other models. `deepfake.fpx` is not in the Face Liveness runtime zip today.

```text
Face-Deepfake-Linux/
└── lib/cpu/
        ├── libFaceLivenessSDK.so
        ├── libonnxruntime.so
        ├── libonnxruntime_providers_shared.so
        └── fpmodels/
                ├── det.fpx
                ├── lmk.fpx
                ├── live.fpx
                └── deepfake.fpx
```

`det.fpx`, `lmk.fpx`, and `live.fpx` load at init. `deepfake.fpx` loads on the first deepfake call.

## Start the API

You do **not** need a license to start the API. The server prints your machine code on startup.

### Option A — Docker

The image refuses a plain `docker run`. It checks that `/etc/machine-id` is a bind mount, that `/dev/shm` is at least ~1.9 GB, and that `CAP_SYS_ADMIN` is set.

```bash
sudo docker compose up --build -d
sudo docker compose logs -f
```

The compose file tags `faceplugin/face-deepfake:local` and publishes **8095**.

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
