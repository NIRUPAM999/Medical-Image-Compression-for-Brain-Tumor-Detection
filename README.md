# Brain Tumor Detection using Vision Transformer (ViT)

## Project Overview

This is a Django-based web application for brain tumor detection using a Vision Transformer (ViT) model.


# Medical Image Compression for Brain Tumor Detection

A deep learning-based medical imaging project designed to optimize the storage and management of brain tumor MRI scans while aiming to preserve diagnostically relevant image features.

## Tech Stack & Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Vision Transformer](https://img.shields.io/badge/Vision_Transformer-ViT-blueviolet?style=for-the-badge)
![Deep Learning](https://img.shields.io/badge/Deep_Learning-AI-orange?style=for-the-badge)
![FHIR](https://img.shields.io/badge/FHIR-HL7-red?style=for-the-badge)
![Image Processing](https://img.shields.io/badge/Image_Processing-Computer_Vision-green?style=for-the-badge)

| Technology | Purpose |
|---|---|
| Python | Core application development and image processing |
| Vision Transformer (ViT) | Image feature representation and compression |
| Deep Learning | AI-based medical image analysis |
| SQLite | Database management |
| FHIR (Fast Healthcare Interoperability Resources) | Standardized healthcare data representation |
| Image Processing Libraries | MRI image preprocessing and compression |

## What It Does

- Processes brain MRI scans for medical image compression.
- Utilizes Vision Transformer-based feature representation.
- Reduces medical image storage requirements.
- Aims to retain diagnostically relevant image information.
- Supports structured healthcare and patient data management.
- Provides a foundation for scalable medical imaging applications.

## How It Works

1. **MRI Image Input:** Brain MRI scans are provided to the system.
2. **Preprocessing:** Images are prepared for further processing.
3. **Feature Representation:** Vision Transformer-based techniques are used to represent relevant image features.
4. **Image Compression:** The image data is compressed to reduce storage requirements.
5. **Data Management:** Medical image information and associated healthcare records are managed through the storage layer.
6. **Output:** Compressed MRI images are made available for further analysis.

## System Workflow

```mermaid
flowchart TD
    A[Brain MRI Scan] --> B[Image Preprocessing]
    B --> C[Vision Transformer]
    C --> D[Image Compression]
    D --> E[Compressed MRI Image]
    E --> F[Healthcare Data Management]
    F --> G[Further Medical Image Analysis]
```

## Project Objective

To explore AI-driven medical image compression techniques that reduce storage overhead while aiming to preserve essential image information for brain tumor analysis.

This is an academic research project and is not intended for clinical diagnosis.


## Setup Instructions

### 1. Clone the Repository

```bash
git clone "https://github.com/Dorerishi/minorproject.git"
cd minorproject
```

### 2. Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Download Pre-trained Model

#### Kaggle Model Download

1. Download the model from: [Brain Tumor Using ViT Kaggle](https://www.kaggle.com/code/hri0123/brain-tumor-using-vit/output)
2. Place the `best_vit_model.pth` file in the `scans/` directory

#### Manual Download Steps

- Go to the Kaggle link
- Download the `best_vit_model.pth`
- Place the file in `scans/best_vit_model.pth`

### 5. Configure Kaggle Credentials

- Create a `kaggle.json` file in the project root
- Add your Kaggle API credentials
- Ensure this file is kept private and not committed to version control

### 6. Run Migrations

```bash
python manage.py migrate
```

### 7. Start Development Server

```bash
python manage.py runserver
```

## Project Structure

- `scans/`: Main application directory
- `minorproject/`: Project configuration
- `media/`: User uploaded files
- `static/`: Static files
- `best_vit_model.pth`: Pre-trained Vision Transformer model
