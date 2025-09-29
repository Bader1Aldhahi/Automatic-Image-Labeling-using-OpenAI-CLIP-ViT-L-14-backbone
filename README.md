# CLIP-Based Automatic Image Labeling

Automatically labels images from the Animals-10 dataset using OpenAI CLIP (ViT-L/14).

## Project Overview

This project uses the CLIP model to assign class labels to images based on engineered text prompts.  
It requires **no additional training**—CLIP computes similarity between image embeddings and text embeddings to predict the class.

## Dataset

- Dataset used: [Animals-10](https://www.kaggle.com/datasets/alessiocorrado99/animals10)  
- The dataset contains 10 animal classes with raw images.

## Method

1. Load the CLIP model and preprocess images.  
2. Generate **text embeddings** for each class using descriptive prompts.  
3. Compute similarity between image embeddings and text embeddings.  
4. Assign the class with the highest similarity as the predicted label.  
5. Compute **per-class and overall accuracy**.

## Performance Results

The model was evaluated on the Animals-10 dataset. Accuracy per class and overall accuracy are as follows:

| Class      | Accuracy  |
|------------|----------|
| Dog        | 96.42%   |
| Spider     | 99.59%   |
| Squirrel   | 98.17%   |
| Horse      | 99.54%   |
| Sheep      | 97.20%   |
| Cat        | 98.44%   |
| Chicken    | 99.42%   |
| Cow        | 95.82%   |
| Butterfly  | 99.57%   |
| Elephant   | 99.72%   |

**Overall Accuracy:** 98.37%         

