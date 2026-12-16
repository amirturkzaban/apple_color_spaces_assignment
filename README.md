# Color Spaces & Image Quality: Apple Image Analysis


An image-processing assignment implemented in a single, clean Jupyter notebook. It downloads a well-known red-apple photo and analyses it with OpenCV.

## What the notebook does

1. Downloads a sample apple image and displays it in **RGB**
2. Converts to **HSV** and shows the H, S and V channels separately
3. Converts to **YCrCb** and inspects Y, Cr and Cb
4. Computes the **raw (uncompressed) size**: `H x W x C x bits / 8`
5. Compares quality while changing **resolution** (1, 1/2, 1/4, 1/8) and **quantization depth** (8, 4, 2, 1 bits), using PSNR and SSIM
6. Compares RGB, HSV and YCrCb for **apple/background segmentation** using Otsu thresholding and a separability score, and explains which space works best and why

## Run it

**Kaggle:** upload `apple_color_spaces_assignment.ipynb`, turn on *Settings -> Internet*, then *Run All*.

**Locally:**
```bash
pip install -r requirements.txt
jupyter notebook apple_color_spaces_assignment.ipynb
```

If the image download fails, the notebook falls back to a synthetic apple so every cell still runs.

## Continuous integration

A GitHub Actions workflow (`.github/workflows/run-notebook.yml`) runs on every push and pull request. It executes the whole notebook from scratch, fails if any cell errors, and uploads the executed notebook plus an HTML report as a downloadable artifact.

## Tech stack

Python, OpenCV, NumPy, pandas, scikit-image, Matplotlib, GitHub Actions
