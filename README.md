# Multi-View Edge Vision for Low-Cost Post-Harvest Produce Grading

> **Project Status:** Active Work-in-Progress (Software Prototype Implemented; Partial Sorting-Gate Structure Built; Closed-Loop Firmware, Database & Multi-Modal Sensing Planned)

An edge-computing prototype investigating low-cost, automated post-harvest quality grading tailored for Bangladeshi smallholder agricultural supply chains. The system captures multiple views of a potato on a rotating stage, runs on-device ONNX classification on a Raspberry Pi 5, aggregates multi-angle predictions into A/B/C quality grades, and forwards sorting decisions to downstream actuation hardware.

---

## Why This Problem Matters (Bangladesh Context)

Post-harvest quality grading remains one of the least digitized stages in Bangladesh's agricultural supply chain:

- **Manual sorting bottlenecks:** Hand sorting is typically slow, subjective, and inconsistent across operators. Fatigue during peak harvest leads to missed surface defects.
- **Cascading post-harvest spoilage:** Undetected rot, fungal lesions, or damaged tubers slip into bulk sacks and cold-storage crates, contaminating healthy produce and contributing to substantial post-harvest losses in perishables.
- **Seasonal labor scarcity & market disputes:** Rural agricultural hubs face labor shortages during peak harvest, while the lack of standardized, objective quality grading creates pricing disputes between farmers, cold-storage operators, and wholesale traders (*aratdars*).
- **Affordability gap:** Imported industrial optical sorters are far out of reach for smallholder farmers and local traders. There is a practical need for an affordable, offline-capable edge-AI alternative built from locally available components and trained on local produce varieties.

---

## Prototype Demo & Media

> **Note:** These captures document the physical prototype and web interface. The enclosure, rotating stage, push arm, and conveyor/sorting-gate body are built/partially assembled; downstream sorting-gate firmware, persistent SQLite logging, and physical UI wiring are planned next steps.

- **Demo Video & Prototype Media (Google Drive):** [Open Media Folder](https://drive.google.com/drive/folders/1VnridtAoVBwXeTlJYouSGTBzxEN9UByi?usp=drive_link)

| Prototype Overview | Scanning Stage & Camera | Sorting Gate Structure (WIP) |
| :---: | :---: | :---: |
| ![Overview](assets/prototype_overview.jpg) | ![Chamber](assets/scanning_chamber.jpg) | ![Sorting Gate WIP](assets/sorting_gate_wip.jpg) |

---

## 1. Current Implementation vs. Planned Architecture

| Subsystem | Physical / Hardware Status | Software / Code Status (In This Repo) | Planned Next Phase |
| :--- | :--- | :--- | :--- |
| **Target Produce** | Potatoes tested | Potatoes only (`Good`, `Lower Quality`, `Rotten`, `Scabs`, `Damaged`) | Expand incrementally to additional Bangladeshi crops (starting with tomatoes) |
| **Vision & Inference** | IMX219 CSI camera inside white enclosure | `YOLOv8n-cls` ONNX Runtime CPU loader (`224×224` RGB float32 `[0, 1]`, 4 threads) + automatic simulation fallback | Curate local Bangladeshi potato datasets under fixed chamber LEDs, proper train/val/test split, macro-F1/confusion matrix, INT8/FP16 latency profiling |
| **Multi-View Policy** | Rotating disc turntable (tested reliably) | 5 frames captured across a configurable window (default `3.0 s`) using a **worst-case** rule (any defect → Grade C) | Systematic ablation comparing worst-case gating, softmax averaging, and weighted majority voting across 3, 5, and 7 views |
| **Web Interface** | Runs over local network | Flask dashboard, live `640×480` MJPEG feed (`picamera2` / OpenCV / synthetic fallback), manual motor & servo test buttons, 10 s watchdog | CSV experiment export and richer evaluation telemetry |
| **Database (SQLite)** | N/A | **Not implemented** in root `app.py` (in-memory session counters only; resets on restart) | Integrate persistent SQLite logging (`scans` table) |
| **Physical UI** | Enclosure cutouts made for panel-mount buttons; **not wired or soldered** | **Not implemented** in active codebase | Wire START/STOP buttons and optional 20×4 I²C LCD + rotary encoder panel |
| **Rotating Stage & Push Arm** | Working flat rotating disc + reliable push arm paddle | Direct RPi 5 GPIO control via `gpiozero` + `lgpio`: motor toggle (`GPIO 17` HIGH/LOW) and push servo (`GPIO 12`, `0° → 90° → 0°`, `400 ms` hold) | Rigid 2020 aluminum extrusion frame, stepper turntable refinement, stiffer servo horns / 4-bar linkages |
| **Sorting Gate & Conveyor** | **Partial body/structure built** (sheet-metal conveyor frame, 3 diverter flap mounts; open-loop belt drifted & calibration incomplete) | **No ESP32 firmware in repo.** RPi currently sends unidirectional 1-byte grades (`A\n`, `B\n`, `C\n`, plus unused `I\n`) at `115200` baud | Commit ESP32 firmware, bidirectional `ACTION:<cmd>` / `STATUS:<ok or err>` protocol, closed-loop conveyor (encoder + PID), IR position sensors |
| **Multi-Modal Sensing** | Not integrated | Not implemented | Calibrated 5 kg load cell + HX711 weight grading; I²C BME280 temperature/humidity telemetry inside bins |
| **Power System** | Bench/battery prototype setup | N/A | Load-tested 12 V 10 A industrial SMPS, isolated 5 V 6 A BEC for servos, star grounding, optional UPS backup |

---

## 2. How the Current Pipeline Works

The active software stack runs a three-state inspection machine (`IDLE → INSPECTING → EJECTING → IDLE`) inside `app.py` with a 10-second watchdog timeout:

1. **Camera Stream (`app.py`):** A background thread continuously captures `640×480` frames using `picamera2` (IMX219 CSI camera), falling back to OpenCV `VideoCapture(0)` or an animated synthetic frame generator on non-Pi machines. Frames are served as an MJPEG stream at `/video_feed`.
2. **Inspecting (`app.py` + `hardware_controller.py`):** When `POST /api/run-inspection` is triggered, the rotating stage motor (`GPIO 17`) turns on and 5 frames are sampled evenly across `capture_span` (default `3.0 s`).
3. **Inference & Grading (`inference_engine.py`):** Each frame is resized to `224×224`, normalized to `[0, 1]`, and classified via ONNX Runtime (`CPUExecutionProvider`). `aggregate_grade()` assigns:
   - **Grade A:** All 5 frames classified as `Good`
   - **Grade B:** No defect frames (`Rotten`, `Scabs`, `Damaged`) and at least 1 `Lower Quality` frame
   - **Grade C:** Any single frame classified as `Rotten`, `Scabs`, or `Damaged`
4. **Serial TX & Eject (`serial_bridge.py` + `hardware_controller.py`):** The grade byte (`A\n`, `B\n`, or `C\n`) is transmitted over USB serial (`115200` baud) to the downstream ESP32 controller, and the push servo (`GPIO 12`) executes an eject sweep (`0° → 90° → 0°`, `400 ms` hold).
5. **State Update:** Session counts, grade counts, last result, and base64 thumbnails are updated in memory and exposed via `/api/status` and `/api/result`.

---

## 3. Repository Structure & Documentation

```text
.
├── app.py                   # Flask server, MJPEG stream, 5-frame inspection state machine
├── hardware_controller.py   # RPi 5 GPIO control (motor on GPIO 17, push servo on GPIO 12) with mock fallback
├── inference_engine.py      # ONNX Runtime classifier, 5-frame aggregation, simulation fallback
├── serial_bridge.py         # USB serial bridge (115200 baud) with auto-reconnect and mock fallback
├── test_camera.py           # Camera verification script
├── templates/index.html     # Operator web dashboard
├── static/
│   ├── css/style.css        # Dashboard styling
│   └── js/main.js           # Polling, controls, and thumbnail display
├── models/
│   └── README.md            # Expected ONNX model specification (weights excluded)
├── assets/                  # Prototype overview, chamber, and WIP sorting-gate images
├── requirements.txt
├── setup.sh
├── .gitignore
└── docs/
    ├── RESEARCH_ROADMAP.md  # Full plan vs. current state and co-design roadmap
    └── dataset_guide.md     # Curated open-source dataset references
```

- **Research Plan & Co-Design Roadmap:** [docs/RESEARCH_ROADMAP.md](docs/RESEARCH_ROADMAP.md)
- **Dataset References & Size-Calibration Notes:** [docs/dataset_guide.md](docs/dataset_guide.md)
- **ONNX Model Spec & Export Guide:** [models/README.md](models/README.md)

*Note: Trained model weights (`models/potato_yolov8n_cls.onnx`) are not stored in this repository. When the file is absent, `inference_engine.py` automatically runs in **simulation mode** with randomized predictions.*

---

## 4. Running Locally (Simulation / Mock Mode)

On Windows/macOS/Linux machines without Raspberry Pi hardware, all hardware and inference layers degrade gracefully to mock/simulation modes:

```bash
python -m venv .venv
source .venv/bin/activate        # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000` in a browser. API health can be checked at `GET /api/health`.

---

## 5. Research Focus & Seeking Guidance

This early-stage prototype is transitioning into an **Edge-AI hardware–software co-design** study tailored for Bangladeshi produce. Planned research questions center on domain shift in local produce datasets, multi-view aggregation trade-offs (`worst-case` vs. `softmax averaging` vs. `majority voting`), Raspberry Pi 5 latency/quantization and CPU contention, and deterministic RPi 5 ↔ ESP32 control with brownout-resilient power rails.

See the full plan and areas where mentorship is sought in [docs/RESEARCH_ROADMAP.md](docs/RESEARCH_ROADMAP.md).

---

## 6. Known Codebase Limitations

- **Sorting-gate firmware missing:** Partial mechanical structure is built, but ESP32 sorting-gate firmware (`.ino`/`.cpp`) is not yet committed to this repository.
- **No database persistence:** Session counts and scan history live in memory only and reset when the Flask server restarts; SQLite integration is planned.
- **No physical UI integration:** Case cutouts for panel-mount buttons exist, but switches and LCD hardware are not wired or supported in the active codebase.
- **Unidirectional serial link:** `serial_bridge.py` does not read acknowledgements or error codes back from the ESP32, and the `I\n` heartbeat command is unused.
- **Timing & compute overhead:** `gpiozero` + `lgpio` uses software-timed PWM (potential servo jitter under CPU load), capture currently decodes JPEG frames before inference, and ONNX Runtime uses 4 CPU threads that can contend with camera/GPIO loops on Raspberry Pi 5.
- **Softmax safeguard:** `inference_engine.py` currently checks `logits.max() > 1.0` before applying softmax; raw logits with all values `<= 1.0` need an explicit probability-sum check before non-softmax exports are used.
- **Simulation skew:** Because simulation mode uses weighted random sampling (`Good`: 45%, `Lower Quality`: 25%, `Grade C` classes: 30%) combined with strict worst-case gating, simulated runs produce Grade C most of the time (~83%).
- **Mock motor status:** In GPIO mock mode, `motor_is_on()` always returns `False`, so manual toggle responses report `on` repeatedly.

---

## 7. Acknowledgements & Project Scope

Initial physical prototyping began as a collaborative multi-member build covering mechanical turntable iteration, conveyor frame assembly, ESP32 bring-up, power diagnostics, and early UI design. This repository represents the ongoing effort to consolidate the codebase, establish reproducible ML evaluation, integrate missing sensing and control modules, and advance the platform as a structured research project.