# MRI & X-ray Disease Prediction

A lightweight repository for training and running deep learning models on MRI and X-ray images to predict disease. Keep this README minimal — replace placeholders with your project-specific values.

## Quick overview
- Train, evaluate, and run inference on medical images (MRI / X-ray).
- Config-driven experiments and checkpointing.
- Lightweight utilities for preprocessing and visualization.

## Requirements
- Python 3.8+
- PyTorch (or your framework of choice)
- Install dependencies:
```bash
pip install -r requirements.txt
```

## Quick start
1. Clone the repo:
```bash
git clone https://github.com/KarthikBytes/mri-xray-disease-prediction.git
cd mri-xray-disease-prediction
```
2. Prepare data under `data/processed/` (images and CSV labels).
3. Train a model (example):
```bash
python src/train.py --config configs/default.yaml
```
4. Evaluate:
```bash
python src/eval.py --config configs/default.yaml --checkpoint experiments/<exp>/checkpoints/best.pth
```
5. Inference (single image):
```bash
python src/infer.py --checkpoint experiments/<exp>/checkpoints/best.pth --image_path data/processed/images/test/img.png
```

## Expected layout (simple)
- configs/                 # YAML config files
- data/processed/          # processed images and label CSVs
- src/
  - train.py
  - eval.py
  - infer.py
  - data/                   # dataset and preprocessing helpers
  - models/                 # model definitions
- experiments/             # checkpoints and logs
- requirements.txt

## Notes & tips
- Use patient-level splits to avoid leakage.
- For imbalanced labels, use class weighting or focal loss.
- Save predictions and metadata for error analysis.

