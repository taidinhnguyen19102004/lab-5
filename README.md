# Lab 5 - Dockerized Multi-Model AIoT Inference Service

Project nay dong goi mot AIoT inference service bang FastAPI va Docker. Service ho tro xu ly du lieu cam bien dang JSON, phan loai anh bang model ONNX nhe, ghi log ket qua inference va co giao dien web de upload anh kiem thu nhanh.

## Tinh nang chinh

- API kiem tra trang thai service: `/health`
- API thong tin model: `/model-info`, `/vision/model-info`
- Inference du lieu cam bien:
  - `/detect-anomaly`
  - `/forecast`
  - `/predict-risk`
- Inference anh:
  - `/classify-image`
  - `/classify-image-annotated`
  - `/classify-image-demo`
- Chay duoc bang Python local, Docker hoac Docker Compose.
- Luu log vao thu muc `outputs/`.

## Cau truc thu muc

```text
app/                 Source code FastAPI va inference logic
docs/                Tai lieu huong dan chay, quan sat va nop bai
models/vision/       Model ONNX va file label ImageNet
optional_examples/   Vi du chuyen doi model bo sung
outputs/             File log inference
sample_images/       Anh mau de test upload
sample_requests/     Request JSON/cURL mau
scripts/             Script tai model va smoke test
tests/               Test API local
Dockerfile           Cau hinh build Docker image
docker-compose.yml   Cau hinh chay service bang Docker Compose
requirements.txt     Thu vien Python can cai
RUN_GUIDE.md         Huong dan chay chi tiet
```

## Yeu cau

- Python 3.10 hoac moi hon
- Docker Desktop hoac Docker Engine
- Trinh duyet web de mo Swagger UI va giao dien upload anh

## Chay local

### Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python scripts/download_vision_model.py
uvicorn app.main:app --reload
```

Neu PowerShell bao loi Execution Policy:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### Linux/macOS/WSL

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python scripts/download_vision_model.py
uvicorn app.main:app --reload
```

Sau khi server chay, mo:

```text
http://127.0.0.1:8000/health
http://127.0.0.1:8000/docs
http://127.0.0.1:8000/classify-image-demo
```

## Chay bang Docker

Build image:

```bash
docker build -t lab5-aiot-inference:v4 .
```

Chay container:

```bash
docker run --rm --name lab5-aiot-api -p 8000:8000 \
  -v $(pwd)/outputs:/app/outputs \
  -v $(pwd)/models/vision:/app/models/vision \
  lab5-aiot-inference:v4
```

Windows PowerShell:

```powershell
docker run --rm --name lab5-aiot-api -p 8000:8000 `
  -v ${PWD}/outputs:/app/outputs `
  -v ${PWD}/models/vision:/app/models/vision `
  lab5-aiot-inference:v4
```

## Chay bang Docker Compose

```bash
docker compose up --build
```

Dung service:

```bash
docker compose down
```

## Test nhanh API

Kiem tra health:

```bash
curl http://127.0.0.1:8000/health
```

Test forecast:

```bash
curl -X POST http://127.0.0.1:8000/forecast \
  -H "Content-Type: application/json" \
  -d @sample_requests/forecast_request.json
```

Test anomaly:

```bash
curl -X POST http://127.0.0.1:8000/detect-anomaly \
  -H "Content-Type: application/json" \
  -d @sample_requests/detect_anomaly_request.json
```

Test upload anh bang UI:

```text
http://127.0.0.1:8000/classify-image-demo
```

## Model anh

Project dung model SqueezeNet ONNX pretrained ImageNet-1K de demo phan loai anh. Neu trong `models/vision/` chua co model, tai bang lenh:

```bash
python scripts/download_vision_model.py
```

Sau khi tai, can co:

```text
models/vision/squeezenet1.1-7.onnx
models/vision/imagenet_classes.txt
```

## Smoke test

```bash
python scripts/smoke_test_local.py
```

Ket qua mong doi:

```text
LOCAL_PIPELINE_TEST_PASS
```

## Tai lieu bo sung

- `RUN_GUIDE.md`
- `docs/HUONG_DAN_CHAY_VA_QUAN_SAT.md`
- `docs/DUONG_DI_MODEL_TRONG_THUC_TE.md`
- `docs/docker_environment_comparison.md`
- `docs/docker_desktop_gui_beginner.md`
- `docs/docker_ubuntu_engine_beginner.md`
- `docs/model_formats_for_students.md`
- `docs/submission_checklist_v4.md`
