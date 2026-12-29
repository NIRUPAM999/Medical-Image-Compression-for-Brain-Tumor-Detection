# Brain Tumor Detection using Vision Transformer (ViT)


# Medical Image Compression for Brain Tumor Detection

An AI-powered medical imaging application that integrates Vision Transformer (ViT)-based brain tumor prediction, MRI image compression, and healthcare data management using a Django-based web application.

## Project Overview

The project focuses on optimizing the storage and management of brain MRI scans while supporting AI-based brain tumor detection.

It combines deep learning, medical image processing, and standardized healthcare data representation to reduce storage requirements while aiming to preserve diagnostically relevant image information.

## Tech Stack & Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Vision Transformer](https://img.shields.io/badge/Vision_Transformer-ViT-blueviolet?style=for-the-badge)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)
![FHIR](https://img.shields.io/badge/FHIR-HL7-red?style=for-the-badge)
![Deep Learning](https://img.shields.io/badge/Deep_Learning-AI-orange?style=for-the-badge)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-Image_Processing-green?style=for-the-badge)

| Technology | Purpose |
|---|---|
| Python | Core application development |
| Django | Backend framework and web application management |
| PyTorch | Deep learning model loading and inference |
| Vision Transformer (ViT) | MRI feature representation and brain tumor classification |
| Hugging Face | Pre-trained Vision Transformer architecture |
| SQLite | Structured data storage and database management |
| FHIR (HL7) | Healthcare data representation and interoperability |
| Image Processing | MRI preprocessing and image compression |
| Kaggle | Pre-trained brain tumor model checkpoint source |

## AI Model Architecture

The project uses the Vision Transformer (ViT) architecture, which applies transformer-based attention mechanisms to image classification tasks.

**Base Model:** `google/vit-base-patch16-224-in21k`

| Model Parameter | Specification |
|---|---|
| Architecture | Vision Transformer (ViT) |
| Model Variant | ViT-Base (ViT-B/16) |
| Developer | Google |
| Input Resolution | 224 × 224 pixels |
| Patch Size | 16 × 16 pixels |
| Number of Image Patches | 196 |
| Transformer Layers | 12 |
| Attention Heads | 12 |
| Hidden Dimension | 768 |
| Model Parameters | Approximately 86 million |
| Pre-training Dataset | ImageNet-21k |
| Pre-training Classes | Approximately 21,000 |
| Model Checkpoint | `best_vit_model.pth` |
| Application | Brain MRI tumor classification |

The base Vision Transformer model was pre-trained on ImageNet-21k, a large-scale image dataset containing approximately 14 million images.

The brain tumor classification application uses a task-specific model checkpoint for MRI image prediction.

**Base Model Reference:** [Google ViT-Base-Patch16-224-In21k](https://huggingface.co/google/vit-base-patch16-224-in21k)

## Key Features

- AI-based brain tumor prediction using Vision Transformer.
- Brain MRI image preprocessing and compression.
- Pre-trained deep learning model integration.
- Optimized medical image storage.
- Structured healthcare and patient data management.
- FHIR-based healthcare data representation.
- Django-based web application.
- Focus on retaining diagnostically relevant image information.

## How It Works

1. **MRI Image Input**

   The user provides a brain MRI scan through the Django web application.

2. **Image Preprocessing**

   The input image is prepared for image processing and model inference. The ViT classification input is formatted to match the model's expected resolution.

3. **Feature Extraction**

   The Vision Transformer processes image patches and uses self-attention mechanisms to capture relationships between different regions of the image.

4. **Brain Tumor Prediction**

   The trained model checkpoint is used to generate a classification prediction from the MRI image.

5. **Medical Image Compression**

   Image compression techniques reduce the storage footprint of MRI scans while aiming to retain relevant medical image information.

6. **Healthcare Data Management**

   Medical image information and associated healthcare records are managed through the application's storage layer.

7. **Output**

   The application provides access to processed MRI images and brain tumor prediction results.

## System Workflow

```mermaid
flowchart TD
    A[Brain MRI Scan] --> B[Django Web Application]
    B --> C[Image Preprocessing]

    C --> D[Vision Transformer]
    C --> E[Medical Image Compression]

    D --> F[ViT Base Patch16 224 In21k]
    F --> G[Brain Tumor Model Checkpoint]
    G --> H[Brain Tumor Prediction]

    E --> I[Compressed MRI Image]

    H --> J[Healthcare Data Management]
    I --> J

    J --> K[FHIR Data Representation]
    J --> L[SQLite and Image Storage]
```

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/NIRUPAM999/Medical-Image-Compression-for-Brain-Tumor-Detection.git
cd Medical-Image-Compression-for-Brain-Tumor-Detection
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**

```powershell
.\venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Download the Pre-trained Model

Download the brain tumor Vision Transformer model checkpoint from the original Kaggle model source.

- Locate the `best_vit_model.pth` file.
- Place the model checkpoint inside the `scans/` application directory.

Expected model location:

```text
minorproject/scans/best_vit_model.pth
```

### 5. Configure Kaggle Credentials

If Kaggle API access is required, configure the credentials using your local Kaggle account.

Never commit `kaggle.json`, API tokens, or other authentication credentials to GitHub.

### 6. Run Database Migrations

```bash
cd minorproject
python manage.py migrate
```

### 7. Start the Application

```bash
python manage.py runserver
```

Open the application in your browser:

```text
http://127.0.0.1:8000/
```

## Project Structure

```text
Medical-Image-Compression-for-Brain-Tumor-Detection/
│
├── minorproject/
│   ├── minorproject/       # Django project configuration
│   ├── scans/              # Medical imaging and prediction application
│   ├── media/              # Uploaded and processed medical images
│   ├── static/             # Static application resources
│   └── manage.py           # Django management script
│
├── requirements.txt        # Python dependencies
├── .gitignore              # Git exclusion rules
├── LICENSE                 # Project license
└── README.md               # Project documentation
```

## Project Objective

To explore the integration of artificial intelligence, computer vision, medical image compression, and healthcare data management for efficient and scalable medical imaging applications.

## Acknowledgements

- Original academic project contributors.
- Google Vision Transformer research.
- Hugging Face model ecosystem.
- Kaggle model and dataset contributors.
- Supporting open-source frameworks and libraries.

## Disclaimer

This project is intended for academic and research purposes only. It is not clinically validated and should not be used as a substitute for professional medical diagnosis.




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
