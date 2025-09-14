# Monocular Depth Estimation with MiDaS on KITTI

This project applies **Intel’s MiDaS** model for monocular depth estimation on the **KITTI Depth Prediction dataset**.

---

## ✨ Features
- Predict depth maps from single RGB images.
- Compare MiDaS predictions with KITTI LiDAR ground-truth.
- Visualization: RGB → MiDaS Raw → MiDaS Aligned → Ground Truth.
- Evaluation using **MAE** (Mean Absolute Error) and **RMSE** (Root Mean Square Error).

---

## 📂 Dataset
- **KITTI Depth Prediction Evaluation**  
- Split used: `val_selection_cropped` (1000 images).  
- Available on Kaggle: [KITTI Depth Prediction Dataset](https://www.kaggle.com/datasets/artemmmtry/kitti-depth-prediction-evaluation)

---

## 📊 Results

Evaluated on 50 validation images:

- **MAE ≈ 4.19 ± 0.79 m**  
- **RMSE ≈ 6.00 ± 0.96 m**

### Example (single sample)
| RGB | MiDaS Raw | MiDaS Aligned | Ground Truth |
|-----|-----------|---------------|--------------|
| ![RGB](outputs/rgb.png) | ![Raw](outputs/pred_rel.png) | ![Aligned](outputs/pred_aligned.png) | ![GT](outputs/gt.png) |

### Multi-sample Grid
![Grid](outputs/example_grid.png)

### Error Distributions
![Hist](outputs/metric_histograms.png)

---

## ⚙️ How to Run
1. Open the notebook in **Kaggle** (GPU + internet enabled).
2. Attach the KITTI dataset from Kaggle.
3. Run the cells step by step.

---

## 📜 Notes
- MiDaS predicts **relative depth** → we align to metric ground-truth using per-image scale + shift.
- Metrics are reported in **meters** (KITTI depths divided by 256).
- Model used: `DPT_Large` (best quality MiDaS variant).
"# midas-depth-estimation-kitti" 
