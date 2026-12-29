# Wire and pole detection for UAVs

Thin wires and poles are hard for a drone to see. This project trains a small camera-only model (YOLOv8n-seg, two classes: `wire` and `pole`) on the [TTPLA aerial dataset](https://github.com/r3ab/ttpla_dataset).

## Results

Mask metrics on 114 validation images (459 used for training), 960 px input.

| Class | Precision | Recall | F1 | mAP50 | mAP50-95 |
|---|---|---|---|---|---|
| All | 0.740 | 0.618 | 0.674 | 0.614 | 0.332 |
| Wire | 0.657 | 0.510 | 0.574 | 0.476 | 0.208 |
| Pole | 0.816 | 0.726 | 0.768 | 0.752 | 0.459 |

Model: 3.39 M parameters, 7.1 MB (PyTorch), 14.0 MB (ONNX).

![Training curves](results/results.svg)
![Confusion matrix](results/confusion_matrix_normalized.svg)
![Predictions on validation images](results/val_batch0_pred.jpg)

## Limitations

- ONNX inference took 643 ms per frame (about 1.6 FPS) on a Colab CPU, without pre- or post-processing. It is not real time.
- Not tested on drone hardware or in flight.
- One dataset and a random image-level split, so scores may be optimistic.
- Thin wires are still missed often.

## Run it

1. Open `thin_obstacle_training.ipynb` in Google Colab and select a T4 GPU.
2. Get TTPLA from the link above and place the images and JSON files in `MyDrive/thin_obstacle/data_original_size_v1/data_original_size_v1/data_original_size/`.
3. Run the cells in order.

To use the trained model:

```python
from ultralytics import YOLO
YOLO("weights/best.pt").predict("your_image.jpg", imgsz=960, conf=0.25, save=True)
```

## Team

Krish Manjunatha Shetty, Disha Joshi, Rohan Narendra, Anusha M S. Department of Aerospace Engineering, RV College of Engineering.

## Credits and licence

Dataset: R. Abdelfattah, X. Wang and S. Wang, "TTPLA", ACCV 2020. Model: [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics), AGPL-3.0.
