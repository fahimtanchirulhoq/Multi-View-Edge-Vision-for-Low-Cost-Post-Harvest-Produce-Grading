# Project Plan, Current Implementation, and Research Roadmap

This document records (1) the research framing and co-design questions, (2) the original full system plan, (3) what has actually been built and how it currently operates, (4) components still incomplete or deferred, (5) the phased research and engineering roadmap, and (6) areas where research mentorship is welcome.

---

## 1. Research Framing & Core Co-Design Questions

This repository is an **early-stage edge-AI prototype** transitioning into a structured research study on low-cost, offline-capable produce grading for Bangladesh. Following an initial collaborative hardware build, the goal is to co-design **deterministic embedded control** and **domain-adapted, lightweight computer vision** under tight compute, power, and cost constraints.

Key questions this project aims to investigate:

1. **Domain Shift & Label Noise (CV/ML):** How much does defect recall drop when models trained on public potato datasets are evaluated on local Bangladeshi varieties under fixed chamber LED lighting, and how many in-domain images are needed to stabilize performance?
2. **Multi-View Policy Under Latency Budgets (Co-Design):** Given the asymmetric cost of missing rotten or damaged tubers, what is the accuracy–latency Pareto frontier across grading policies (`worst-case`, `softmax averaging`, `majority voting`) and view counts (`3`, `5`, `7` views)?
3. **Edge Compute, Quantization & Contention (Embedded + ML):** On a Raspberry Pi 5 CPU, how do ONNX precision (`FP32` vs. `FP16`/`INT8`) and thread allocation affect inference latency, CPU contention with camera/GPIO loops, and thermal throttling?
4. **Deterministic Dual-Controller Coordination & Power Integrity (Embedded):** How can a framed RPi 5 ↔ ESP32 protocol (sequence IDs, CRC, ACK/retry, watchdog E-stop), IR event triggers, encoder-based PID conveyor control, and isolated servo power rails eliminate open-loop timing drift and brownouts?

---

## 2. Original Target Plan

The initial design goal was a low-cost, tabletop automated produce grading system tailored for smallholder farmers, cold-storage operators, and wholesale traders in Bangladesh using locally sourced components and edge hardware:

- **Multi-View Visual Grading:** A 360° rotating inspection chamber with an overhead CSI camera capturing multiple angles per item so hidden defects are not missed.
- **On-Device AI Classification:** Lightweight neural inference running locally on a Raspberry Pi 5 without cloud connectivity, classifying produce defects into `Grade A`, `Grade B`, and `Grade C`.
- **Automated Transport & 3-Bin Sorting:** A push arm to transfer each scanned item onto a motorized conveyor belt, followed by three servo-driven diverter flaps to route items into Grade A, B, and C bins.
- **Multi-Modal & Environmental Sensing:**
  - Load cell + HX711 amplifier for weight-based size grading (`Small` / `Medium` / `Large`).
  - IR photo-interrupters or limit switches along the conveyor to replace timing guesses with deterministic position events.
  - DHT22 or BME280 sensors inside storage bins for temperature and humidity telemetry.
- **Dual User Interface & Persistence:** A local Flask web dashboard with live video and scan history backed by SQLite, paired with a physical operator panel (20×4 I²C LCD, rotary encoder, and hardware START/STOP buttons).
- **Robust Power Architecture:** An enclosed 12 V 5 A SMPS feeding a 5 V 3 A buck converter for compute, raw 12 V for the conveyor motor driver (L298N), and a separate 5 V 2 A BEC for the servo bank with a single star ground.
- **Future Multi-Crop Scope:** Extending beyond potatoes to tomatoes, apples, and oranges once the core pipeline was validated.

---

## 3. What Has Been Completed (And How)

Due to hardware faults, sourcing constraints, and compute/timing limits, the working prototype was scoped down to a single-commodity (potato) visual grading pipeline.

### 3.1 Active Codebase in This Repository
- **Web Server & State Machine (`app.py`):** Implements the `IDLE → INSPECTING → EJECTING → IDLE` cycle, a `640×480` MJPEG camera feed (`/video_feed`), manual hardware test routes (`/api/motor/toggle`, `/api/servo/eject`), capture-span tuning (`/api/settings/capture-span`), and a 10-second hard watchdog timeout.
- **ONNX Inference Wrapper (`inference_engine.py`):** Loads `models/potato_yolov8n_cls.onnx` (`224×224` RGB float32 `[0, 1]`, 4 CPU threads) for 5 classes (`Good`, `Lower Quality`, `Rotten`, `Scabs`, `Damaged`). Includes a simulation fallback when the model file is absent. Implements conservative **worst-case** 5-frame aggregation (all 5 `Good` → A; any defect → C; otherwise B).
- **Direct GPIO Controller (`hardware_controller.py`):** Controls the stage motor via `GPIO 17` (digital ON/OFF) and the push/eject servo via `GPIO 12` (`gpiozero` + `lgpio`, `0° → 90° → 0°`, `400 ms` hold). Includes stdout mock mode for non-Pi development.
- **USB Serial Bridge (`serial_bridge.py`):** Connects to `/dev/ttyUSB0` or `/dev/ttyACM0` (or auto-detected USB/ACM port) at `115200` baud with a background reconnect thread, sending single-byte grades (`A\n`, `B\n`, `C\n`) to the downstream ESP32.
- **Frontend Dashboard (`templates/index.html`, `static/`):** Clean browser UI with live video preview, inspection trigger, session counters, frame thumbnails, and manual test buttons.

> *Note: `serial_bridge.py` is currently unidirectional (no ACK/readback), and the `I\n` heartbeat command is defined but unused in `app.py`. The simplified direct-GPIO setup above differs slightly from later physical prototype iterations noted in Section 3.2; aligning software and hardware revisions is tracked in Phase 2.*

### 3.2 Physical Prototype Evolution
- **Rotating Scanning Platform (3 Iterations):**
  1. *Rolling-pin rollers* — scrapped due to bracket binding in CAD and lack of locally available smooth pins.
  2. *Twin diagonal belts* — failed in cardboard mockups (potatoes slid sideways or spun on a single fixed axis).
  3. *Flat rotating disc with closed-cell foam* — **adopted**. Reliably rotated potatoes of varying sizes in place for 360° capture.
- **Eject / Push Arm:** Designed as a flat paddle sweeping across the rotating disc to transfer tubers onto the conveyor; proved to be the most mechanically reliable actuator during testing.
- **Sorting Gate & Conveyor Body (Partial):** The physical conveyor body and three diverter flap mounts were partially assembled on a sheet-metal frame with a brushed 12 V DC gearmotor and L298N driver (open-loop, no encoder). In early tests, only the Grade A flap moved reliably (slow ~1.5 s sweep); Grade B and C flaps suffered from timing drift against the open-loop belt speed. Final firmware is not yet in this repository.
- **Power System Workaround:** The initial 12 V 5 A SMPS sagged to ~6 V under load despite showing 12.0 V unloaded. Temporary testing relied on aged 3S 11.1 V 2200 mAh LiPo packs (30–40 min runtime, single charger, voltage sag under peak servo/motor draw).
- **Model Training Notes:** Public potato image data suffered from mislabeled samples, class imbalance, and lighting mismatch against the chamber LEDs. After manual cleaning and rotation/color-jitter augmentation, a lightweight `YOLOv8n-cls` model was exported to ONNX (`224×224`, `simplify=True`). Heavier variants (`YOLOv8s-cls` and two-model ensembles) were dropped after proving too slow on the Raspberry Pi 5 CPU. The exported `.onnx` binary is not committed to this repository; see [`../models/README.md`](../models/README.md) for expected input specifications and simulation fallback details.

---

## 4. Components Not Yet Completed or Deferred

| Component | Hardware / Physical Status | Software / Repo Status | Root Cause / Blocker |
| :--- | :--- | :--- | :--- |
| **Sorting gate & conveyor** | Partial body/structure assembled (3 flap mounts, sheet-metal conveyor) | **No ESP32 firmware in repo** | Timing drift in open-loop; firmware & calibration pending |
| **Closed-loop conveyor speed** | No encoder fitted | Not implemented | No quadrature encoder or PID loop |
| **Conveyor rigid frame** | Marginal (sheet metal flexes) | N/A | Needs rigid extrusion frame |
| **Database (SQLite)** | N/A | **Not implemented** in root `app.py` | Root server currently uses in-memory dict |
| **Physical UI (LCD / buttons)** | Button cutouts made in enclosure; switches & LCD not wired/soldered | **Not implemented** in active codebase | Deferred due to integration time |
| **Load cell + HX711 weight sensing** | Not integrated | Not implemented | Initial load cell was defective (severe zero drift) |
| **IR / limit-switch position sensors** | Not wired | Not implemented | Timing remained software-estimated |
| **Bin temp/humidity sensors** | Not mounted | Not implemented | Deferred due to integration time |
| **Multi-crop classifier** | N/A | Deferred | Dataset quality, training time, and edge FPS constraints |
| **Industrial SMPS power supply** | Pending replacement | N/A | Original unit failed under load |

---

## 5. Phased Research & Engineering Roadmap

### Phase 1 — Codebase Hygiene & Reproducible ML Baseline
1. **Fix minor software issues:**
   - Replace `logits.max() > 1.0` check in `inference_engine.py` with explicit probability-sum validation.
   - Integrate persistent SQLite logging (`scans` table) and CSV export for reproducible experiment tracking.
   - Fix mock-mode `motor_is_on()` state tracking and clarify servo duty-cycle/angle comments in `hardware_controller.py`.
2. **Bangladeshi produce & in-domain dataset curation:** Combine curated local open-source datasets (e.g., Dhaka-market potato varieties cataloged in [`dataset_guide.md`](dataset_guide.md)) with labeled images captured directly inside the chamber under fixed LED lighting to reduce domain shift. Document class counts, train/val/test splits, and dataset provenance cleanly.
3. **Formal evaluation (no unverified claims):** Measure per-class precision/recall, macro-F1, confusion matrix, and false-negative rate on defect classes (`Rotten`, `Scabs`, `Damaged`).
4. **Multi-view aggregation ablation:** Compare the current **worst-case** rule against **element-wise softmax averaging** and **weighted majority voting** across 3, 5, and 7 views.
5. **Edge benchmarking & contention profiling:** Profile end-to-end inference latency, thread allocation/CPU load against camera & GPIO loops, and thermal behavior on Raspberry Pi 5 (FP32 vs. FP16/INT8 ONNX).

### Phase 2 — Deterministic Mechatronics & Power
1. **Power overhaul:** Install a bench load-tested 12 V 10 A industrial SMPS, a dedicated 5 V 6 A BEC for servos, and a single star-ground terminal block (plus optional UPS battery backup).
2. **Rigid, closed-loop conveyor:** Rebuild the frame with 2020 aluminum extrusion; replace the DC motor with a quadrature-encoder gearmotor running a PID speed loop on the ESP32.
3. **Bidirectional serial & ESP32 firmware:** Commit the ESP32 firmware and upgrade the single-byte link (`A`/`B`/`C`) to a verified `ACTION:<cmd>` / `STATUS:<ok or err>` protocol with sequence IDs, CRC, acknowledgements, and emergency stop (`ESTOP`).
4. **Hardware position triggers:** Add IR photo-interrupters after the push arm, at the first diverter flap, and past the last flap so sorting actuation is event-driven rather than delay-estimated.
5. **Fast 3-bin flaps:** Redesign diverter mounts with short, stiff servo horns / 4-bar linkages (targeting 60° servo travel → 90° flap sweep), aiming to substantially reduce actuation time relative to the current ~1.5 s sweep.

### Phase 3 — Multi-Modal Fusion & Generalization
1. **Gravimetric integration & size baseline:** Install a verified 5 kg load cell + HX711, calibrate against known reference weights, extend the database schema with `weight_g`, and fuse visual grade with size class (optionally benchmarking against camera-calibrated bounding-box area sizing noted in [`dataset_guide.md`](dataset_guide.md)).
2. **Bin microclimate telemetry:** Add I²C BME280 sensors (one per storage bin) logging timestamped temperature and humidity into a dedicated SQLite table with dashboard plots.
3. **Physical operator panel:** Complete soldering and wiring of panel-mount START/STOP buttons and evaluate the optional LCD/encoder panel for screenless field operation.
4. **Incremental multi-crop expansion (Bangladesh context):** Train custom models and expand beyond local potato varieties to additional Bangladeshi produce (e.g., tomatoes) only after the potato baseline meets target accuracy and throughput.

---

## 6. Areas Where Research Guidance Is Welcome

As an early-stage prototype, mentorship and feedback are specifically sought on:

- **Hardware–algorithm co-design**—balancing model complexity, quantization, and multi-view sampling against real-time SBC–MCU control deadlines.
- **Dataset curation & evaluation rigor** for local Bangladeshi produce (reducing label noise, preventing split leakage, and choosing metrics for asymmetric defect costs).
- **Deterministic embedded architecture** on the ESP32 (FreeRTOS task partitioning, hardware PWM, encoder PID, fault-tolerant serial framing, and power/latency profiling).
- **Scoping the minimum viable study** to prioritize the highest-impact upgrades for a reproducible benchmark or paper.

---

## Related Documentation
- [Repository Overview (`README.md`)](../README.md)
- [Model Specification (`models/README.md`)](../models/README.md)
- [Dataset Reference Guide (`docs/dataset_guide.md`)](dataset_guide.md)
