# Advanced Deepfake Detection

A web app and pipeline that classify a video as real or fake. It extracts faces with MTCNN, scores each frame with Inception-ResNet-v2, and combines the frame scores into one decision for the clip.

This repository accompanies the paper [Advanced Deepfake Detection Using Inception-ResNet-v2](https://link.springer.com/chapter/10.1007/978-981-97-2053-8_11) (ICCIS 2023) by Anjali Kaushik, Dhyey Nilesh Doshi, Sandip Mal and Lokesh Malviya, VIT Bhopal University.

## Status

The trained weights (`python/deepfake-detection-model.h5`) and the training code are not in this repository. The app loads the weights at start-up, so it will not run without that file.

## Method in the paper

1. **Face extraction.** MTCNN finds faces, including small and partly hidden ones.
2. **Frame features.** 299×299 face crops go through a frozen, ImageNet-pretrained Inception-ResNet-v2.
3. **Classification head.** Global average pooling, dense layers (128, 64, 32), dropout of 0.5, and a two-way softmax.
4. **Video decision.** Majority vote or mean probability over the sampled frames.

## Results

Validation accuracy on more than 23,000 DFDC videos, as reported in the paper:

| Model | Accuracy |
|---|---:|
| **MTCNN + Inception-ResNet-v2** | **91.41%** |
| XceptionNet | 85.5% |
| Plain CNN | 84.9% |

The model reached 96.5% sensitivity and 92.8% specificity.

## The web app

The app is a simpler version of this pipeline. It takes an uploaded `.mp4`, keeps about one frame per second, crops faces with MTCNN (with a 30% margin), resizes each crop to 128×128, and labels the video by majority vote over the crops. It then deletes the upload and the extracted frames.

To run it with your own weights:

1. Install Flask (older than 2.3, because the code imports `flask.Markup`), TensorFlow/Keras, `mtcnn`, `opencv-python`, `scikit-learn`, `numpy` and `pillow`. The original package versions were not recorded. The code also uses `cgitb`, which Python 3.13 removed.
2. Save a Keras model as `python/deepfake-detection-model.h5`. It must accept 128×128×3 input scaled to 0–1 and output two classes, with 0 for fake and 1 for real.
3. From the repository root:

```bash
mkdir -p videos
FLASK_APP=app.py flask run
```

## Repository layout

| Path | Contents |
|---|---|
| `app.py` | Flask app for uploading and scanning an `.mp4` |
| `python/dataPrep.py` | Frame extraction and resizing |
| `python/faceDetection.py` | Face cropping, model prediction and majority vote |
| `templates/`, `static/` | Web pages and styles |

## Citation

```bibtex
@inproceedings{kaushik2024deepfake,
  author    = {Anjali Kaushik and Dhyey Nilesh Doshi and Sandip Mal and Lokesh Malviya},
  title     = {Advanced Deepfake Detection Using Inception-ResNet-v2},
  booktitle = {Communication and Intelligent Systems},
  series    = {Lecture Notes in Networks and Systems},
  volume    = {967},
  publisher = {Springer},
  year      = {2024}
}
```
