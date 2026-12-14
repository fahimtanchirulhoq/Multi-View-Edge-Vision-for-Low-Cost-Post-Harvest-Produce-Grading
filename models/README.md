# Models Directory

This directory is the expected location for the trained ONNX classification model used by `inference_engine.py`:

```text
models/potato_yolov8n_cls.onnx
```

## Current Status
Trained model weights are **not committed** to this repository.

## Expected Model Specification
- **Filename:** `potato_yolov8n_cls.onnx`
- **Architecture:** `YOLOv8n-cls` (lightweight image classification backbone, fine-tuned on 5 potato classes)
- **Export format:** ONNX (`simplify=True`, opset compatible with ONNX Runtime CPU execution)
- **Input tensor:** `float32`, shape `(1, 3, 224, 224)`, RGB channel order, pixel values normalized to `[0.0, 1.0]`
- **Output:** 5-class probability vector / logits (indices `0–4`)

## Class Index & 5-Frame Grading Mapping

`inference_engine.py` applies a conservative **worst-case** rule across 5 captured frames:

| Index | Class           | 5-Frame Grading Rule (`aggregate_grade`) |
| :---: | :-------------- | :--------------------------------------- |
| `0`   | `Good`          | Grade `A` only if **all 5 frames** are `Good` |
| `1`   | `Lower Quality` | Grade `B` if at least 1 frame is `Lower Quality` and **no** Grade `C` class appears |
| `2`   | `Rotten`        | Grade `C` if **any** frame matches |
| `3`   | `Scabs`         | Grade `C` if **any** frame matches |
| `4`   | `Damaged`       | Grade `C` if **any** frame matches |

## How to Export

From a fine-tuned 5-class Ultralytics checkpoint (GPU/CUDA recommended for training):

```bash
pip install ultralytics
python - <<'EOF'
from ultralytics import YOLO
model = YOLO("path/to/your_finetuned_best.pt")  # 5-class potato checkpoint (not stock yolov8n-cls.pt)
model.export(format="onnx", imgsz=224, simplify=True)
EOF
mv path/to/your_finetuned_best.onnx models/potato_yolov8n_cls.onnx
```

*Note: `inference_engine.py` currently checks `logits.max() > 1.0` before applying softmax. Standard `YOLOv8n-cls` ONNX exports typically output softmax probabilities, but if you export raw logits, update that safeguard before running inference.*

## Simulation Fallback
If `models/potato_yolov8n_cls.onnx` is absent (or `onnxruntime` is unavailable), `inference_engine.py` automatically enters **simulation mode** and returns randomized class probabilities so the Flask dashboard, state machine, and mock hardware layers can be tested end-to-end.

## Planned Updates
- Publish reproducible training configuration, dataset split manifest, and verified evaluation metrics (confusion matrix, macro-F1, per-class defect recall, and latency on Raspberry Pi 5).
- Attach verified model weights via GitHub Releases or Git LFS once the in-domain dataset refresh is complete.