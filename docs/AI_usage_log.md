# KADERO — AI & Tool Usage Log

1. **Dataset Inspection & Split Rebalance (Roboflow)**
   - **Used for:** Inspected project `safety-equipment-monitor` (`Jbo2wVnzMNpfBxkFmVHI`), found all 2,750 images in `train` with 0 in `val`/`test` and no version created, rebalanced to 1,925 train / 550 val / 275 test, and generated Version 1 (`KADERO Baseline`).
   - **Kept vs. Changed:** Kept the 9 original class names and bounding-box labels unchanged (`Gloves`, `Hardhat`, `Mask`, `NO-Gloves`, `NO-Safety Vest`, `No-Head-PPE`, `No-PPEs`, `Safety Cone`, `Safety Vest`); noted that annotations were only spot-checked on one example rather than fully audited and that no safety-glasses class exists.

2. **Model Architecture Shift (Blueprint Custom CNN → RF-DETR Nano)**
   - **Used for:** Selected RF-DETR Nano fine-tuning instead of implementing a custom PyTorch CNN detector from scratch.
   - **Kept vs. Changed:** Kept the Tier 2 PPE compliance monitoring scope, live webcam / uploaded image & video input goals, and target benchmarks ($\ge 75\%$ $\text{mAP}@0.50$, $20\text{–}30\text{ FPS}$, $\le 1\text{ s}$ static image latency); changed the detector architecture to RF-DETR Nano.

3. **Colab GPU & Drive Troubleshooting**
   - **Used for:** Diagnosed initial lack of GPU (`GPU available: False`), switched runtime to T4 GPU (~15 GB VRAM), resolved Google Drive OAuth permission propagation errors by approving access on the matching account, and re-downloaded/reinstalled temporary `/content/` assets after runtime changes.
   - **Kept vs. Changed:** Kept checkpoints saved to `/content/drive/MyDrive/KADERO/rfdetr_nano_baseline` and continued using Colab Secrets (`ROBOFLOW_API_KEY`) rather than hardcoding credentials.

4. **Training Dependencies Fix**
   - **Used for:** Resolved `ModuleNotFoundError: No module named 'pytorch_lightning'` inside `model.train()` after downloading `rf-detr-nano.pth`.
   - **Kept vs. Changed:** Installed `"rfdetr[train,loggers]"` and resumed training on the existing setup without starting duplicate runs.

5. **Post-Training Evaluation, Demo & Repo Packaging**
   - **Used for:** Evaluating the trained RF-DETR Nano checkpoint, saving sample outputs to `results/`, recording the 3–5 minute demo video (including failure analysis), building the 10–12 slide PDF, and updating `README.md`.
   - **Kept vs. Changed:** Will report only real measured metrics and observed failure cases once evaluation completes.
