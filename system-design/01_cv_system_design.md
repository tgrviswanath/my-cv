# Computer Vision System Design

## Designing Production CV Systems

Building a CV system for production is very different from a Jupyter notebook. You need to think about latency, throughput, model versioning, and failure handling.

```
CV System Architecture:
  Client (Web/Mobile/IoT)
          ↓ Image/Video
  API Gateway (rate limiting, auth)
          ↓
  Preprocessing Service
  (resize, normalize, format convert)
          ↓
  Model Serving Layer
  ├── Real-time: FastAPI + ONNX/TorchServe (< 100ms)
  ├── Batch:     Celery + GPU workers (throughput)
  └── Edge:      TFLite/ONNX on device (offline)
          ↓
  Post-processing (NMS, thresholding, formatting)
          ↓
  Results Storage + Cache
  ├── Redis (recent results, < 1 hour)
  └── S3 + PostgreSQL (persistent storage)
          ↓
  Client Response
```

---

## Model Serving Patterns

### Synchronous (Real-Time Inference)

```python
# FastAPI + ONNX Runtime for low-latency inference
import onnxruntime as ort
import numpy as np
from fastapi import FastAPI, UploadFile
from PIL import Image
import io

app = FastAPI()

# Load model once at startup (not per request!)
session = ort.InferenceSession(
    "model.onnx",
    providers=["CUDAExecutionProvider", "CPUExecutionProvider"]
)
input_name = session.get_inputs()[0].name

def preprocess(image_bytes: bytes) -> np.ndarray:
    img = Image.open(io.BytesIO(image_bytes)).convert("RGB")
    img = img.resize((224, 224))
    arr = np.array(img, dtype=np.float32) / 255.0
    arr = (arr - [0.485, 0.456, 0.406]) / [0.229, 0.224, 0.225]
    return arr.transpose(2, 0, 1)[np.newaxis, :]  # NCHW

@app.post("/predict")
async def predict(file: UploadFile):
    image_bytes = await file.read()
    input_tensor = preprocess(image_bytes)
    outputs = session.run(None, {input_name: input_tensor})
    probabilities = softmax(outputs[0][0])
    top_k = np.argsort(probabilities)[-5:][::-1]
    return {
        "predictions": [
            {"class": LABELS[i], "confidence": float(probabilities[i])}
            for i in top_k
        ]
    }
```

### Asynchronous (Batch Processing)

```python
# Celery worker for GPU batch inference
from celery import Celery
import torch
from torchvision import transforms

app = Celery('cv_tasks', broker='redis://localhost:6379/0')

# Load model once per worker process
model = None

def get_model():
    global model
    if model is None:
        model = torch.load('model.pt', map_location='cuda')
        model.eval()
    return model

@app.task(queue='gpu_inference')
def process_image_batch(image_paths: list[str]) -> list[dict]:
    """Process a batch of images on GPU."""
    transform = transforms.Compose([
        transforms.Resize(256),
        transforms.CenterCrop(224),
        transforms.ToTensor(),
        transforms.Normalize([0.485, 0.456, 0.406], [0.229, 0.224, 0.225])
    ])

    images = torch.stack([
        transform(Image.open(p).convert('RGB'))
        for p in image_paths
    ]).cuda()

    with torch.no_grad():
        outputs = get_model()(images)
        predictions = torch.softmax(outputs, dim=1)

    return [
        {"path": p, "class": LABELS[pred.argmax()], "confidence": pred.max().item()}
        for p, pred in zip(image_paths, predictions)
    ]
```

---

## Designing an Image Classification Service

```
Requirements:
  - Classify images into 1000 categories
  - < 200ms latency for real-time
  - 10,000 images/hour for batch
  - 99.9% uptime

Scale estimation:
  Real-time: 100 req/sec × 200ms = 20 concurrent requests
  Batch: 10,000/hr = 2.8 images/sec (easy for GPU)
  Storage: 10,000 images/hr × 500KB = 5GB/hr

Architecture:
  ┌─────────────────────────────────────────────────┐
  │                  API Layer                       │
  │  POST /classify (sync, < 200ms)                 │
  │  POST /classify/batch (async, returns job_id)   │
  └──────────────────┬──────────────────────────────┘
                     │
         ┌───────────┴───────────┐
         ▼                       ▼
  ┌─────────────┐         ┌─────────────┐
  │  Real-time  │         │   Batch     │
  │  Workers    │         │   Workers   │
  │  (CPU/GPU)  │         │  (GPU only) │
  │  3 replicas │         │  2 replicas │
  └─────────────┘         └─────────────┘
         │                       │
         └───────────┬───────────┘
                     ▼
              ┌─────────────┐
              │   Results   │
              │   Storage   │
              │ Redis + S3  │
              └─────────────┘
```

---

## Designing a Real-Time Object Detection System

```
Use case: Retail shelf monitoring (detect out-of-stock items)

Requirements:
  - Process 50 camera feeds simultaneously
  - Detect objects in < 500ms per frame
  - Alert when shelf is empty
  - Store detection history

Architecture:
  IP Cameras → RTSP Stream → Frame Extractor (1 fps)
                                    ↓
                             Message Queue (Kafka)
                             Topic: "frames"
                                    ↓
                          Detection Workers (GPU)
                          YOLOv8 inference
                                    ↓
                    ┌───────────────┴───────────────┐
                    ▼                               ▼
             Alert Service                   Storage Service
             (empty shelf → Slack)           (PostgreSQL + S3)
```

```python
# Frame extraction from RTSP stream
import cv2
from kafka import KafkaProducer
import base64
import json
import time

def stream_frames(camera_url: str, camera_id: str, fps: int = 1):
    producer = KafkaProducer(
        bootstrap_servers=['localhost:9092'],
        value_serializer=lambda v: json.dumps(v).encode()
    )
    cap = cv2.VideoCapture(camera_url)
    frame_interval = 1.0 / fps

    while True:
        ret, frame = cap.read()
        if not ret:
            break

        # Encode frame as JPEG
        _, buffer = cv2.imencode('.jpg', frame, [cv2.IMWRITE_JPEG_QUALITY, 85])
        frame_b64 = base64.b64encode(buffer).decode()

        producer.send('frames', {
            'camera_id': camera_id,
            'timestamp': time.time(),
            'frame': frame_b64,
        })
        time.sleep(frame_interval)
```

---

## Model Versioning & A/B Testing

```python
# Model registry with version management
class ModelRegistry:
    def __init__(self, storage_path: str):
        self.storage = storage_path
        self.models = {}  # version → model

    def register(self, version: str, model_path: str, metadata: dict):
        """Register a new model version."""
        self.models[version] = {
            "path": model_path,
            "metadata": metadata,
            "registered_at": datetime.utcnow().isoformat(),
            "traffic_pct": 0,
        }

    def set_traffic(self, version: str, percentage: int):
        """Route X% of traffic to this version (A/B testing)."""
        self.models[version]["traffic_pct"] = percentage

    def get_model_for_request(self, request_id: str):
        """Deterministic routing based on request_id."""
        import hashlib
        hash_val = int(hashlib.md5(request_id.encode()).hexdigest(), 16) % 100

        cumulative = 0
        for version, config in self.models.items():
            cumulative += config["traffic_pct"]
            if hash_val < cumulative:
                return version, self.load_model(version)

        return "stable", self.load_model("stable")

# Usage: 90% traffic to v1, 10% to v2 (canary)
registry = ModelRegistry("/models")
registry.register("v1", "/models/resnet50_v1.onnx", {"accuracy": 0.92})
registry.register("v2", "/models/efficientnet_v2.onnx", {"accuracy": 0.94})
registry.set_traffic("v1", 90)
registry.set_traffic("v2", 10)
```

---

## Performance Optimization

```python
# 1. Batch inference (process multiple images at once)
# Single image: 50ms
# Batch of 32: 80ms total = 2.5ms per image (20x speedup)

# 2. Model quantization (INT8 vs FP32)
# FP32 model: 100MB, 50ms inference
# INT8 model: 25MB, 15ms inference (3x faster, ~1% accuracy drop)

# 3. TensorRT optimization (NVIDIA GPUs)
import tensorrt as trt
# Converts ONNX to optimized TensorRT engine
# Typical speedup: 2-5x over PyTorch

# 4. Async preprocessing pipeline
import asyncio
from concurrent.futures import ThreadPoolExecutor

executor = ThreadPoolExecutor(max_workers=4)

async def preprocess_async(image_bytes: bytes) -> np.ndarray:
    loop = asyncio.get_event_loop()
    return await loop.run_in_executor(executor, preprocess, image_bytes)

# 5. Result caching (same image → same result)
import hashlib

def get_cache_key(image_bytes: bytes) -> str:
    return hashlib.sha256(image_bytes).hexdigest()

async def predict_with_cache(image_bytes: bytes, cache: redis.Redis):
    key = get_cache_key(image_bytes)
    cached = await cache.get(key)
    if cached:
        return json.loads(cached)

    result = await run_inference(image_bytes)
    await cache.setex(key, 3600, json.dumps(result))
    return result
```

---

## Interview Q&A

### Q1: How do you reduce inference latency for a CV model in production?
1. **Model optimization**: ONNX export, TensorRT, quantization (INT8)
2. **Batching**: Process multiple images together (GPU utilization)
3. **Caching**: Cache results for identical/similar images
4. **Hardware**: GPU > CPU (10-100x faster for CNNs)
5. **Async preprocessing**: Don't block inference with I/O
6. **Model selection**: EfficientNet vs ResNet — smaller model, similar accuracy
7. **Early exit**: For easy cases, exit at shallow layers

### Q2: How do you handle model drift in production?
Monitor: prediction confidence distribution, class distribution, input image statistics. Alert when distributions shift significantly. Retrain triggers: scheduled (weekly), performance-based (accuracy drops below threshold), data-based (new data available). Use shadow mode: run new model alongside old, compare outputs before switching.

### Q3: Design a face recognition system for 1M users
```
Enrollment: Upload photo → detect face → extract 512-d embedding → store in vector DB
Recognition: Upload photo → detect face → extract embedding → ANN search (FAISS/Pinecone)

Key components:
  - Face detection: MTCNN or RetinaFace
  - Embedding: ArcFace (state-of-the-art)
  - Vector search: FAISS (local) or Pinecone (managed)
  - Threshold: cosine similarity > 0.6 = match

Scale: 1M embeddings × 512 floats × 4 bytes = 2GB (fits in RAM)
Latency: FAISS IVF index → < 10ms for 1M vectors
```
