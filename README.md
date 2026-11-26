# A U-Net Approach for Denoising and Restoring Old Film Reels

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Official code repository for the research paper:  
**"A U-Net Approach for Denoising and Restoring Old Film Reels"**  
*KLE Technological University, Hubballi, India*

---

## 📖 Overview
Historical film reels suffer from complex, non-linear analog degradations including physical scratches, dust specks, emulsion decay, temporal flicker, and scanner noise. Traditional filtering techniques and generic restoration networks often blur fine structures or fail on real analog artifacts.

This project introduces a **Residual U-Net (ResUNet)** framework specifically engineered for archival film restoration using the **Old Film Restoration Dataset (OFRD)**.

### ✨ Key Contributions
- **Residual U-Net Architecture:** Combines multi-scale skip pathways from U-Net with residual learning blocks ($1 \times 1$ conv alignment, BN, two $3 \times 3$ conv layers, ReLU, and residual addition) for stable training and texture reconstruction.
- **Residual Noise Correction:** The network predicts a residual noise-correction map $R_\theta(I_d)$ added to the degraded input: $\hat{I}_c = I_d + R_\theta(I_d)$.
- **Two-Phase Progressive Training:**
  - **Phase 1 (Global Structure Learning):** Trained at $192 \times 192$ resolution (Adam, LR: $1 \times 10^{-4}$, Batch Size: 4, 15 Epochs, MSE loss).
  - **Phase 2 (Fine-Grained Texture Recovery):** Fine-tuned at $256 \times 256$ resolution (Adam, LR: $5 \times 10^{-5}$, Batch Size: 1, 10 Epochs, StepLR, AMP enabled).

---

## 📊 Quantitative Results
Evaluated on the held-out OFRD test set against baseline architectures:

| Model Architecture | PSNR (dB) ↑ | SSIM ↑ |
| :--- | :---: | :---: |
| Standard CNN Baseline | 28.50 | 0.82 |
| Plain U-Net Baseline | 32.75 | 0.88 |
| **Proposed Residual U-Net (Ours)** | **35.15** | **0.91** |

---

## 📁 Repository Structure
```text
ML denoising image/
├── ml-final12.ipynb      # Complete pipeline: data loading, ResUNet model, 2-phase training, & evaluation
├── requirements.txt      # Python dependencies
├── .gitignore            # Git ignore rules for datasets & heavy weights
└── README.md             # Project documentation & benchmark results
```

---

## 🚀 Getting Started

### 1. Installation
Clone the repository and install required packages:
```bash
git clone https://github.com/Siddarthgaikwad/film-reel-denoising-ResUnet.git
cd film-reel-denoising-ResUnet
pip install -r requirements.txt
```

### 2. Dataset
This framework is evaluated on the **Old Film Restoration Dataset (OFRD)** available on Kaggle.  
The dataset contains pairs of authentic degraded film frames and their clean ground-truth counterparts.

### 3. Running the Pipeline
Open and execute [`ml-final12.ipynb`](ml-final12.ipynb) in Jupyter Notebook, Google Colab, or Kaggle:
- **Phase 1 Training:** Runs base training at $192 \times 192$ with Automatic Mixed Precision (AMP) and gradient clipping.
- **Phase 2 Training:** Fine-tunes high-frequency details at $256 \times 256$ to produce `best_model_gem3.pth`.
- **Evaluation:** Evaluates validation PSNR/SSIM curves and generates restored sample frames.

---

## 👥 Authors
- **Siddarth Gayakawad** — KLE Technological University (`01fe23bci051@kletech.ac.in`)
- **Swathi P Biradar** — KLE Technological University (`01fe23bci111@kletech.ac.in`)
- **Vaishnavi Tiwari** — KLE Technological University (`01fe23bci086@kletech.ac.in`)
- **Adarsh Dodamani** — KLE Technological University (`01fe23bci050@kletech.ac.in`)
- **Dr. Uday Kulkarni** — KLE Technological University (`uday_kulkarni@kletech.ac.in`)

---

## 📜 Citation & License
This project is open-sourced under the MIT License.
