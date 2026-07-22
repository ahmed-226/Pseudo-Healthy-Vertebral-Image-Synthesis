# AI-Powered Diagnostic and Prognostic Pipelines for Spine and Spinal Cord Disorders

An end-to-end deep learning framework for automated vertebral fracture assessment using GANs and machine learning classifiers.

## Overview

This project presents a comprehensive pipeline that automates the diagnosis and severity assessment of vertebral compression fractures from CT scans. Using a conditional GAN model, the framework reconstructs pseudo-healthy vertebrae from fractured scans to extract meaningful features for accurate fracture severity classification.

## Features

- **Automated Vertebral Segmentation**: Coarse-to-fine 3D segmentation with spine localization and vertebra identification
- **GAN-Based Reconstruction**: Conditional GAN model reconstructs pseudo-healthy vertebrae while preserving anatomical consistency
- **Guided Attention Module**: GradCAM++ heatmaps guide the generation network to focus on healthy regions
- **Height Loss Measurement**: Extracts relative height loss features (PreRHLV, MidRHLV, PostRHLV) for classification
- **Multi-Classifier Support**: XGBoost, RUSBoost, and Two-Stage XGBoost for fracture severity prediction
- **Class Imbalance Handling**: Employs stratified cross-validation and imbalance-aware algorithms

## Framework Architecture

The system consists of five integrated modules:

1. **Segmentation Module**: Extracts individual vertebrae and generates masks with anatomical labels
2. **Preprocessing Module**: Spine straightening, vertebral alignment, and mask generation
3. **Attention Module (GAM)**: GradCAM++ for guiding reconstruction toward healthy regions
4. **Generative Module**: Two-stage coarse-to-fine inpainting GAN for pseudo-healthy vertebra generation
5. **Classification Module**: Machine learning models for fracture severity prediction

## Dataset

- **VerSe 2019**: Public benchmark dataset for vertebral analysis in CT scans
- **Subjects**: 160 subjects from 141 patients
- **Fracture Classes**: Non-fractured (1,217 cases), Mildly fractured (142 cases), Moderately fractured (96 cases), Severely fractured (51 cases)
- **Vertebrae**: Thoracic and lumbar only

## Results

### Segmentation Performance
- **Spine Localization Error**: 13.85 ± 12.14 mm
- **Segmentation Dice Score**: 0.93

### Classification Accuracy
- **XGBoost**: 60.34% (best performance)
- **Two-Stage XGBoost**: 59.49%
- **RUSBoost**: 40.51%

### GAN Metrics
- PSNR, SSIM, Dice Coefficient, RHDR, and Macro-F1 Score

## Technical Stack

- **Deep Learning**: PyTorch, TensorFlow
- **Models**: U-Net, GAN, SEResNet50, XGBoost
- **Computer Vision**: DICOM processing, Multi-Planar Reconstruction (MPR)
- **ML Techniques**: Gradient boosting, contrastive learning, attention mechanisms

## Key Innovations

- **Coarse-to-Fine Generation**: Two-stage inpainting approach for improved reconstruction quality
- **Contextual Attention**: Patch-based matching for realistic pattern blending
- **Anatomical Consistency**: Spine straightening and vertebral alignment preservation
- **Multi-Loss Training**: Adversarial, reconstruction, dice, edge, and height prediction losses



## References

- Payer et al. - Coarse-to-Fine Vertebrae Localization and Segmentation with U-Net (2019)
- Wang et al. - High-Resolution Image Synthesis with Conditional GANs (2017)
- Löffler et al. - Vertebral Segmentation Dataset with Fracture Grading (2020)
- Bukas et al. - Patient-Specific Virtual Spine Straightening and Vertebra Inpainting (MICCAI 2021)

## Authors

- Dr. Muhammad Rushdi
- Ahmed Mahmoud
- Eman Emad

## License

This project is part of academic research at Cairo University. Please refer to the LICENSE file for details.

---

**Note**: This framework is designed for research purposes. Clinical deployment requires regulatory approval and additional validation.