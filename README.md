# Advanced Deepfake Detection

A web app and pipeline that classify a video as real or fake. It extracts faces with MTCNN, scores each frame with Inception-ResNet-v2, and combines the frame scores into one decision for the clip.

This repository accompanies the paper [Advanced Deepfake Detection Using Inception-ResNet-v2](https://link.springer.com/chapter/10.1007/978-981-97-2053-8_11) (ICCIS 2023) by Anjali Kaushik, Dhyey Nilesh Doshi, Sandip Mal and Lokesh Malviya, VIT Bhopal University.

## How it works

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

## Repository layout

| Path | Contents |
|---|---|
| `app.py` | Flask app for uploading and scanning an `.mp4` |
| `python/faceDetection.py` | Face extraction |
| `python/dataPrep.py` | Frame preparation |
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
