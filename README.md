# Explainable Brain Tumor Detection from MRI

TensorFlow / Keras | EfficientNet-B0 | Grad-CAM | TensorBoard

4-class classification (glioma, meningioma, pituitary, no tumor) and tumor detection on BRISC 2025,
with explanations checked against expert tumor masks.

![00_dashboard](figures/00_dashboard.png)

| Metric (test set) | Value |
|---|---|
| Test accuracy | 96.5% |
| Macro F1 | 96.5% |
| Detection sensitivity | 96.0% |
| Detection specificity | 100.0% |
| CAM pointing game | 26.9% |
| CAM energy inside tumor | 9.4% |

Accuracy 95% CI: 95.3% to 97.6%

## Method
- Duplicate-image leakage check, separate validation set for all decisions
- Baseline CNN vs two-stage transfer learning
- Temperature scaling and a validation-chosen screening threshold
- Grad-CAM (from scratch), Integrated Gradients, occlusion, weight-randomization sanity check

## Results
![05_learning_curves](figures/05_learning_curves.png)
![06_model_comparison](figures/06_model_comparison.png)
![07_confusion_matrix](figures/07_confusion_matrix.png)
![08_roc_pr](figures/08_roc_pr.png)
![09_tumor_detection](figures/09_tumor_detection.png)
![10_calibration](figures/10_calibration.png)
![17_tsne](figures/17_tsne.png)

## Interpretability
![13_gradcam_vs_mask](figures/13_gradcam_vs_mask.png)
![14_gradcam_localization](figures/14_gradcam_localization.png)
![15_interpretability_methods](figures/15_interpretability_methods.png)
![16_sanity_check](figures/16_sanity_check.png)

## Limitations
- 2D slices only; no patient IDs are available, so patient-level leakage cannot be excluded.
- No external validation. Not for clinical use.

## Data
BRISC 2025 (Fateh et al., arXiv:2506.14318), CC BY 4.0.

## Author
Raeen Ahani Azari · [GitHub](https://github.com/Raeen123)
