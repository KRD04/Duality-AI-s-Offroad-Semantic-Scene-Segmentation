# Semantic Segmentation using DeepLabV3+

## 📦 Setup

### Install dependencies
pip install -r requirements.txt

---

## ▶️ Training

Run:

python train.py

This will:
- Train DeepLabV3+ model
- Save best model as: best_model.pth

---

## ▶️ Testing / Inference

Run:

python test.py

Outputs will be saved in:
outputs/

---

## 📊 Metrics

The script will print:
- Loss
- IoU Score
- Pixel Accuracy

---

## 🔁 Reproducibility

To reproduce results:
1. Use same dataset structure
2. Run train.py
3. Run test.py

---

## ⚙️ Requirements

- Python 3.10+
- PyTorch
- segmentation_models_pytorch
- OpenCV
- NumPy
- tqdm

---

## 📁 Dataset Structure

dataset/
  train/
    rgb/
    masks/
  test/
    Color_Images/
    Segmentation/

---

## 📌 Notes

- Images are resized to 512×512 during training
- Masks are mapped to 6 classes
- TTA is used during testing for better results

---

## 📈 Expected Output

- Segmentation masks
- Metrics printed in terminal
- Improved IoU with TTA