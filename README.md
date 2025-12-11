Evaluating the Robustness of a ResNet-50 Model for Real vs Fake Face Image Detection
📌 Project Overview

This project investigates the robustness of a ResNet-50 convolutional neural network in detecting real vs. GAN-generated fake face images.
The model is trained and evaluated on a curated dataset containing real images and fake images produced by various GAN architectures, including StyleGAN, ProGAN, and others.

The goal is to build a reliable system that helps users distinguish authentic human faces from AI-generated synthetic faces, a growing necessity in the age of deepfakes and digital misinformation.

│── README.md
│── appendix/
│ ├── data
│ ├── images(samples)
│ └── colab_notebooks/
│ ├── Data.ipynb
│ ├── ML_1.ipynb
│ ├── ML2.ipynb
│── ──models/
│ ├── best_resnet50.pth

📦 Dataset
Check the README_DATASET.txt for the links to the dataset
Preprocessing performed:

Resizing to 224×224

Normalization (ImageNet mean/std)

Data augmentation (horizontal flip, color jitter)

Class balancing

Additional denoising for specific GAN outputs (StyleGAN)

🧠 Model: ResNet-50

The model uses pretrained ImageNet weights and a modified fully connected layer to output:

0 → Fake  
1 → Real

Key Features:

Fine-tuned last several layers

Adam optimizer with learning rate scheduling

Early stopping based on validation loss

Saved checkpoints each epoch

Best model saved automatically

🚀 How to Run the Model

1. Clone the repository
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>

2. Upload notebooks to Google Colab

All training was performed in Colab.
You can simply open the .ipynb files in the final/colab_notebooks/ folder

Run training

👩‍💻 Author

Faith Sang
