Duplicate Devanagari Manuscript Detection

This repository presents a deep learning-based approach for detecting duplicate or visually similar Devanagari manuscript images. The system is built upon a Siamese Network architecture using MobileNetV3-Small as the feature extractor and trained with Triplet Loss to learn robust and discriminative embeddings.

Project Overview

- Objective: Identify duplicate or near-duplicate Devanagari manuscript images for archival and cataloging purposes.

- Architecture: Siamese Network with MobileNetV3-Small backbone.

- Training Strategy: Triplet Loss (Anchor, Positive, Negative) to optimize embedding space.

- Applications: Digital archiving, historical document preservation, automated indexing of Indic (or any ohter) script collections.

- Methodology
The model learns to map manuscript images into a compact embedding space where similar images are close together and dissimilar ones are far apart. MobileNetV3-Small ensures efficient feature extraction suitable for deployment on low-resource devices. Triplet Loss enhances the network’s ability to distinguish subtle visual differences and similarities.

- Data Augmentation
To improve generalization and robustness, we employed a comprehensive data augmentation pipeline tailored to the characteristics of Devanagari manuscripts. Techniques included:

Random rotations, scaling, and translations to simulate scanning variations.

Elastic distortions and perspective warping to mimic handwriting irregularities.

Gaussian noise, blurring, and contrast adjustments to reflect document aging and degradation.

Patch dropout and occlusion to simulate physical damage and ink smudges.

These augmentations were applied dynamically during training to maximize diversity and prevent overfitting.

- Dataset
The training dataset consists of curated triplets of Devanagari manuscript images, annotated for visual similarity. It includes variations in handwriting, printing styles, noise, and degradation typical of historical documents.

- Evaluation
The model is evaluated using manually verifying the images

- Installation
bash
git clone https://github.com/your-repo/Similar-Devanagari-Manuscript-Detection.git
cd Similar-Devanagari-Manuscript-Detection
pip install -r requirements.txt

Usage
From Jupyter Notebook, run Duplicate_Manuscript_Detection_R01.ipynb

Citation
If you use this work, please cite:

Your Name, "Duplicate Devanagari Manuscript Detection Using MobileNetV3-Small Siamese Network", 2025.
