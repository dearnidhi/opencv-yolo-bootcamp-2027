# OpenCV Crash Course: 2027 Edition

Short, modern OpenCV course. No camera or Raspberry Pi needed.

## Setup

```bash
venv\Scripts\activate
pip install opencv-contrib-python matplotlib numpy ultralytics "supervision[assets]" onnx onnxruntime
pip install easyocr
pip uninstall -y opencv-python-headless
```

The last line matters: EasyOCR installs a second "headless" OpenCV that breaks `cv2.imshow` (webcam window).

## Modules (one notebook = one video)

Every module shows where its tools are used in real industry: CCTV analytics, factory inspection, and edge devices like Raspberry Pi.

| # | Notebook | Topic | Used in industry for | Time |
|---|---|---|---|---|
| 1 | `01_intro_basics` | Read/save, color spaces, resize, crop, rotate | Camera input, ROI, color checks | 30 min |
| 2 | `02_image_processing` | Blur, threshold, Canny, morphology, CLAHE | Defect inspection, night CCTV cleanup | 20 min |
| 3 | `03_contours_drawing` | Drawing, contours, bounding boxes | Counting and measuring parts, dashboards | 15 min |
| 4 | `04_video_realtime` | Video loop, FPS, webcam/RTSP | Live CCTV and edge camera pipelines | 15 min |
| 5 | `05_yolo_detection` | YOLO26 detection | Intrusion alerts, PPE checks | 15 min |
| 6 | `06_tracking_counting` | Tracking + line counter | Traffic and footfall counting | 15 min |
| 7 | `07_custom_training` | Train on your own data | Custom defects, products, PPE | 20 min |
| 8 | `08_segmentation` | YOLO-seg + SAM | Area measurement, privacy blur, fast labelling | 15 min |
| 9 | `09_ocr` | Read text and numbers | Number plates, labels, meter displays | 15 min |
| 10 | `10_onnx_deployment` | ONNX export + speed | Running on Raspberry Pi, Jetson, servers | 15 min |

## Folders (created automatically when you run the notebooks)

| Folder | What's inside |
|---|---|
| `input/` | Images and videos we read |
| `output/` | Images and videos we save |
| `models/` | Model files (`.pt`, `.onnx`) |
| `scripts/` | Webcam `.py` scripts made by modules 4 and 5 |
| `runs/` | Training results from module 7 |
| `datasets/` | Training dataset from module 7 |
