# Robust Offroad Terrain Segmentation

**Team GitInit**

## Overview
This repository contains the code, model weights, and documentation for our improved semantic segmentation model designed for offroad terrain. Our model significantly outperforms the baseline by addressing class imbalance through weighted loss and data augmentation.

## Folder Structure
*   `Scripts/`: Contains the training (`train_segmentation.py`) and testing (`test_segmentation.py`) scripts.
*   `Model_Weights/`: Contains the trained checkpoint `segmentation_head_enhanced.pth`.
*   `Report/`: Contains the project report and supporting visualizations.

## Environment Requirements
To run this code, you need a Python environment with the following dependencies:
*   Python 3.10
*   `torch` (PyTorch)
*   `torchvision`
*   `ultralytics` (for DINOv2 dependencies)
*   `opencv-python`
*   `tqdm`
*   `matplotlib`
*   `numpy`
*   `Pillow`

**Note for macOS Users:** Ensure you have the MPS-enabled version of PyTorch if you want hardware acceleration on Apple Silicon.

## Step-by-Step Instructions

### 1. Setup Data
Ensure the `Offroad_Segmentation_Training_Dataset` is located in the parent directory or properly referenced in the scripts. The expected structure is:
```
Offroad_Segmentation_Training_Dataset/
    train/
        Color_Images/
        Segmentation/
    val/
        Color_Images/
        Segmentation/
```

### 2. Run Training (Reproduction)
To reproduce the training process and generating the model weights:
```bash
cd Scripts
python train_segmentation.py
```
*   This will run for 30 epochs.
*   It will automatically calculate class weights.
*   Checkpoints and logs will be saved to a `train_stats` folder.

### 3. Run Inference / Testing
To test the model on validation data:
```bash
python test_segmentation.py
```
*(Note: Ensure you update the model path in the test script to point to `../Model_Weights/segmentation_head_enhanced.pth` if needed).*

## Results
*   **Final Mean IoU:** 0.3502 (Improved from 0.2361)
*   **Key Improvements:** Better detection of Logs, Rocks, and Bushes.

See the `Report/Project_Report.html` for detailed analysis and graphs.
