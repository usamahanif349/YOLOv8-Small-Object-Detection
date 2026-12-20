AI375 Computer Vision - Assignment 2
Small Object Detection Using YOLOv8
Usama Hanif | F2023376276

Dataset: VisDrone2019-DET
https://www.kaggle.com/datasets/banuprasadb/visdrone-dataset

Random seed: 42.

Original experiment: 2,000 training images, 300 validation images and 300 test images.

Improved experiment: 6,471 training images and 300 validation images. All three models were compared using the same original 300 test images.

Existing normalized YOLO labels were used. Images were selected from their original splits. Test images were not used for training.

**Models and Training**

- Baseline: Pretrained YOLOv8n (COCO).
- Original model: YOLOv8n fine-tuned for 10 epochs.
- Improved model: YOLOv8n fine-tuned for 40 epochs using the complete training split.

Original training configuration: batch size 16, image size 640, AdamW optimizer, initial learning rate 0.001.

Environment: Google Colab with Tesla T4 GPU.

Dependencies: ultralytics, torch, torchvision, kagglehub, torchmetrics, pycocotools, numpy, pandas, matplotlib, Pillow, PyYAML, tqdm and OpenCV.

**Evaluation**

All three models were evaluated using the same 300 test images, 640-pixel input and six common categories: person, bicycle, car, motorcycle, bus and truck.

Pedestrian and people categories were merged. Van and both tricycle categories were excluded from shared evaluation.

Precision and recall use confidence 0.25 and IoU 0.5. AP uses confidence 0.001, NMS IoU 0.7 and standard COCO AP detection limits (100).

FPS represents inference-only throughput. This is a shared-class subset evaluation, not an official VisDrone benchmark.

**Final Results**

Baseline / 10-Epoch / 40-Epoch:

- Precision: 0.6542 / 0.6540 / 0.6252
- Recall: 0.0657 / 0.2817 / 0.3793
- mAP@50: 0.0540 / 0.2215 / 0.2895
- mAP@50-95: 0.0300 / 0.1232 / 0.1665
- Small Object AP: 0.0074 / 0.0413 / 0.0620
- FPS: 130.68 / 134.54 / 125.20

The improved model achieved approximately 8.3 times the baseline small-object AP. Both training duration and dataset size were increased, so their individual contributions cannot be isolated.

**Reproduction**

Open CV_Assignment_2_YOLOv8.ipynb in Google Colab, enable GPU and execute the cells in order to reproduce the original experiment.

Use CV_Assignment_2_Improved (1).ipynb for the extended training and three-model comparison, following the original experiment and required model paths.

The repository contains trained weights, experimental results, configuration files, graphs, detection comparisons and the updated technical report.

The original confidence comparison corresponds to the baseline and 10-epoch models.

**Demo**

The 20-second demo uses the original 10-epoch fine-tuned YOLOv8n model on a Windows PC, receiving a live Android IP Webcam stream pointed at prerecorded aerial traffic footage.

The recording demonstrates actual object detection inference. The traffic scene itself is not live. On-screen FPS was not included.
