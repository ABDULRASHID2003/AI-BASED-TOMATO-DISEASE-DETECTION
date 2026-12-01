# AI-Based Tomato Plant Disease Detection

An academic project exploring deep learning and a mobile application to identify tomato leaf diseases and provide treatment guidance.

## Project overview

The project is designed for smallholder farmers and other tomato growers. It uses a convolutional neural network (CNN) trained with tomato leaf images and a Flutter mobile interface to present a predicted disease class and related treatment or prevention guidance.

The intended workflow is to capture or select a tomato leaf image, classify it using a TensorFlow Lite model on an Android device, display the predicted class and confidence, and present relevant treatment and prevention recommendations.

## Dataset classes

The project scope covers nine classes:

- Bacterial Spot
- Early Blight
- Late Blight
- Leaf Mold
- Septoria Leaf Spot
- Spider Mites
- Target Spot
- Tomato Yellow Leaf Curl Virus
- Healthy

## Technology

- Python, TensorFlow and Keras for model development
- TensorFlow Lite for mobile model deployment
- Flutter and Dart for the Android application

## Model results

The project training report recorded 97.12% training accuracy and 96.54% validation accuracy after 50 epochs. These are reported project results, not an independent reproduction or guarantee of performance on new field images.

## Repository status

**This GitHub repository is currently an incomplete source snapshot.** The tracked files include Flutter project metadata and configuration, but the application source directory, trained model asset and dataset are not present in the current main branch. Consequently, the application cannot be built from this repository as it stands.

This README describes the academic project scope; it does not claim that all described components are currently available in this repository.

## Planned repository contents

A complete source release should include, where appropriate:

- Flutter application source under lib/
- Required application assets and model files
- Model training notebooks or scripts
- Dataset documentation and source attribution
- Setup instructions and screenshots

Large datasets and model files should be distributed responsibly and should not be committed if they exceed GitHub's practical file limits.

## Developer

**Imoro Abdul Rashid**  
BSc Information Technology, University of Energy and Natural Resources (UENR), Ghana

## Academic use

This project was developed for academic and learning purposes. Model performance can vary with image quality, lighting, camera conditions and field conditions. Users should seek appropriate agricultural advice before applying treatments.
