# KADERO
Real-time PPE compliance detection and worker tracking using custom PyTorch CNN and OpenCV.
# KADERO: Kinetic Automated Detection of Equipment in Real-time Operations

**Author:** Kamron Robinson  
**Institution:** Houston Community College  
**Course:** ITAI 1378 Computer Vision and AI  
**Tier Level:** Tier 2 (Custom PyTorch Object Detection + Multi-Object Tracking)

---

## 📌 Project Overview
KADERO is a real-time computer vision monitoring application engineered to detect Personal Protective Equipment (PPE) compliance on industrial and construction sites. The system pairs a custom-designed PyTorch convolutional detector with a multi-object tracking module to identify workers, verify required safety gear (such as hard hats, safety vests, masks, and gloves), and monitor compliance over time across live camera feeds and uploaded imagery.

---

## 🏗️ Architecture & Technical Approach
KADERO operates as a multi-component pipeline:
1. **Input Handling:** OpenCV (`cv2`) handles frame-by-frame capture from a live webcam feed or image uploads.
2. **Detection Network:** A custom Deep Convolutional Neural Network (CNN) built from scratch in pure PyTorch (`torch.nn`), featuring dual output heads:
   - Coordinate regression head predicting bounding boxes $[x, y, w, h]$.
   - Classification head outputting class logits.
3. **Tracking Module:** Multi-object tracking (benchmarking Centroid Tracking and ByteTrack) to maintain continuous tracking IDs for individual workers across consecutive video frames.
4. **Safety Rule Engine:** Flags workers missing mandatory gear and logs safety compliance status.

---

## 📊 Dataset & Target Classes
* **Source:** Roboflow Workspace (`w211444371-student-hccs-edu`)
* **Total Volume:** 2,750 pre-annotated images
* **Classes (5 Categories):**
  1. `Hardhat`
  2. `Safety Vest`
  3. `Mask`
  4. `Gloves`
  5. `NO-Gloves` (direct non-compliance tracking)
* **Pipeline Integration:** Automated retrieval into Google Colab and local training pipelines via the Roboflow SDK, feeding into custom PyTorch `DataLoader` batches with coordinate normalization and data augmentation.

---

## 🎯 Target Success Metrics
* **Primary Metric (Detection Accuracy):** $\ge 75\%$ Mean Average Precision ($\text{mAP}@0.50$) on the validation/test splits.
* **Secondary Metric (Inference Speed):** $20\text{–}30\text{ FPS}$ on real-time live webcam video ($\le 50\text{ ms}$ latency per frame).
* **Image Upload Latency:** $\le 1.0\text{ second}$ per evaluated static image.

---

## 🗓️ 16-Week Milestone Plan

| Week | Phase | Milestone | Deliverable |
| :--- | :--- | :--- | :--- |
| **Week 10** | 🧭 Blueprint | Midterm Submission | Architecture blueprint, repository setup, slide deck |
| **Week 12** | 🔌 First Working Demo | Pipeline Prototype | Custom PyTorch model structure defined; forward pass verified |
| **Week 13** | 🛠 Make It Yours | Training & Integration | Model trained on Roboflow data; live OpenCV video + tracker integrated |
| **Week 14** | 📈 Improve & Measure | Evaluation & Tuning | Benchmark test mAP@0.50, measure FPS, refine tracking stability |
| **Week 15** | 🎥 Package & Present | Final Delivery | 3–5 minute video demonstration, finalized codebase, and documentation |

---

## ⚠️ Risk Management & Plan B

| Identified Risk | Impact | Contingency Plan (Plan B) |
| :--- | :--- | :--- |
| **Data Quality Issues** | Mismatched or noisy annotations degrading model training | Fall back to an alternative verified PPE dataset on Roboflow Universe |
| **Local Conversion Errors** | File structure mismatch between local drives and PyTorch loaders | Ingest and download the dataset directly into Google Colab via Roboflow API |
| **Tracking / Zone Logic Complexity** | Complex spatial boundary zones overloading pipeline | De-scope virtual boundary zones and focus strictly on worker ID tracking |

---

## 💻 Tech Stack & Cost
* **Frameworks & Libraries:** PyTorch, Torchvision, OpenCV, NumPy
* **Data & Version Control:** Roboflow, Git, GitHub
* **Compute:** Google Colab (Free T4 GPU), Local Laptop
* **Budget:** **$0.00 (100% Free Tier)**

Update now: Project summary, dataset details (safety-equipment-monitor v1, 2,750 images, 1,925/550/275 split, 9 classes, unverified labels / no safety-glasses class), setup/run steps, and what changed from the blueprint (custom CNN $\rightarrow$ RF-DETR Nano).

nclude these exact sections and numbers:

Project Title & Overview: KADERO — Tier 2 PPE compliance detection system using a fine-tuned RF-DETR Nano (30.2M parameters) object detection model on still images.

Scope Change: Scoped from live video and tracking to still-image inference so the core trained model, evaluation metrics, speed baseline, and demo could be reliably completed and verified on schedule. Live video and tracking are deferred to future work.

Dataset: Roboflow safety-equipment-monitor (ID Jbo2wVnzMNpfBxkFmVHI), Version 1, 2,750 total images split into 1,925 train / 550 validation / 275 test across 9 unchanged classes (no safety-glasses class; annotations unverified; duplicate/leakage audit not yet performed).

Training & Evaluation Results:

Trained for 15 epochs on a Colab T4 GPU, saving best weights to Google Drive (/content/drive/MyDrive/KADERO/rfdetr_nano_baseline, including checkpoint_best_total.pth and checkpoint_best_ema.pth).

Validation: 80.54% mAP@0.50, 48.69% mAP@0.50:95, 78.78% precision, 77.71% recall.

Held-Out Test (275 images, score cutoff 0.001): 82.97% mAP@0.50 (exceeds the 75% target), 49.80% mAP@0.50:95, 55.20% mAP@0.75 (results/test_metrics.json).

Inference Speed Baseline:

Measured on 30 preloaded test images on a Colab T4 GPU using unoptimized detector.predict (5 warm-up runs, torch.cuda.synchronize()): 25.7 ms mean, 23.1 ms median, 38.9 FPS sequential prediction rate (results/speed_baseline.json).

Explicitly note that this excludes disk I/O, live camera capture, tracking, and drawing/UI overhead.

Sample Results & Edge Cases: Mention r2.png / first_test_prediction.jpg for normal PPE detections, r1.png for overlapping labels/crowded framing, and r4.png / r3.png / r5.png for out-of-domain and novelty edge cases.
| :--- | :--- | :--- |
## 💻 DEMO
https://drive.google.com/file/d/1ICkOZ_-o7gfeaj9LfUhgBxQcG3CUPohD/view?usp=sharing
