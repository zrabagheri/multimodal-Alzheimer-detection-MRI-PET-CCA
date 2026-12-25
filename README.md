# Multimodal Alzheimer's detection from MRI and PET

A small demonstration notebook for combining structural MRI and metabolic PET images to classify Alzheimer's disease stages. It follows the idea of my MSc thesis, published as:

> Bagheri, Z., Hosseinzadeh, H. (2026). Early Alzheimer's detection using multimodal imaging with canonical correlation analysis. *International Journal of Intelligent Systems: Theory and Applications in Medical Science and Industries*, 1(2). [doi:10.83303/istam.2026.1256165](https://doi.org/10.83303/istam.2026.1256165)

The notebook was written in 2025 and uploaded to GitHub in 2026.

**Please note:** this notebook is a simplified version written for teaching and illustration. It does not reproduce the analysis or the results reported in the paper. In particular, it uses a single 80/20 train/test split (the paper uses repeated 5-fold cross-validation) and PLS canonical correlation from scikit-learn as the fusion step. Please refer to the paper for the reported results.

## What the notebook does

1. Loads 64 × 64 MRI and PET slices for three classes (300 images per modality).
2. Extracts texture features (GLCM) and shape features (HOG) from each image.
3. Trains an SVM on MRI features alone, PET features alone, and on the fused features after canonical correlation.
4. Reports accuracy, a classification report and a confusion matrix.

In the run saved in the notebook, accuracy on the single test split was 0.85 (MRI), 0.78 (PET) and 0.87 (fused). With 60 test images, these numbers vary noticeably with the split.

## Data

The images are not included. The notebook expects two folders of images (`MRI/` and `PET/`) in Google Drive; change the paths in the second cell to point to your own copy.

## Requirements

See `requirements.txt`. The notebook was run in Google Colab.

## License

MIT
