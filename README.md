
# Explainable Diabetic Retinopathy Screening
This repository explores the design of an explainable machine learning system for early detection of diabetic retinopathy (DR) using a smartphone-based screening application.

Diabetic retinopathy is a leading cause of preventable blindness if left undetected. Early screening can significantly reduce the risk of vision loss, but access to specialized diagnostic equipment is limited in many regions. This project investigates how ML-powered screening, combined with clear, stakeholder-appropriate explanations, can help bridge that gap.

# Use Case: Mobile Blindness Screening

The system is designed as a smartphone app that can be used by trained nurses or volunteers to perform retinal screenings. Patients look into the smartphone camera through a low-cost lens attachment (e.g., a 3D-printed holder), enabling fundus-style retinal imaging without large commercial devices.

Such a setup has the potential to:
* Lower screening costs
* Enable mobile or home-based screenings
* Increase access in underresourced or remote areas

The app does not provide a medical diagnosis. Instead, it identifies potential risk and encourages patients to seek follow-up care from medical professionals for confirmatory testing and treatment.

A key focus of this project is explainability: ensuring that screening results are understandable, trustworthy, and appropriate for both healthcare workers and patients.

# Training Data

The model is trained on a large dataset of retinal fundus images captured under varied imaging conditions. Each image is labeled by clinicians according to diabetic retinopathy severity:

```
0 - No DR
1 - Mild
2 - Moderate
3 - Severe
4 - Proliferative DR
```

As with real-world medical data, the dataset contains noise in both image quality and labels. The data originates from the APTOS 2019 Blindness Detection dataset, which reflects realistic clinical variability.

# Model
A ResNet50 convolutional neural network is used for diabetic retinopathy classification. The repository primarily relies on a pre-trained model, though the training pipeline is included for reference.

The trained model and data are available via an external storage link and can be loaded directly for inference and explainability analysis.


