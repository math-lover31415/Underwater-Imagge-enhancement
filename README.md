# Underwater Image Enhancement

A deep learning based underwater image enhancement system using a lightweight frequency-aware CNN architecture.

The model separates images into low-frequency and high-frequency components, enhances them using dedicated networks, and performs final refinement using an encoder-decoder network with Dark Channel Prior based attention.

## Architecture

- Frequency decomposition into LF and HF components
- Separate enhancement networks for LF and HF features
- Encoder-decoder refinement network with DCP-based attention
- Three-stage training strategy:
  - Identity reconstruction
  - DCP-guided enhancement
  - Ground-truth restoration

## Results

Trained on LSUI and evaluated on UIEB.

- SSIM: 0.8125
- PSNR: 19.1813
- UIQM: 1.1837
- Parameters: 0.21M

## Setup

Install dependencies:

```bash
pip install -r requirements.txt
```
Train:
```bash
python train.py
```
Evaluate:
```bash
python test.py
```
## Requirements
- Python
- PyTorch
- NumPy
- SciPy
- Pillow
