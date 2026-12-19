AI375 Computer Vision - Assignment 2
Small Object Detection Using YOLOv8
Usama Hanif | F2023376276

Dataset: VisDrone2019-DET
https://www.kaggle.com/datasets/banuprasadb/visdrone-dataset
Random seed: 42. Training: 2000; validation: 300; test-dev: 300.
Existing normalized YOLO labels were used. Images were sampled from their original splits. Test images were not used for training.

Models: pretrained YOLOv8n (COCO) and YOLOv8n fine-tuned on ten VisDrone classes.
Training: 10 epochs, batch 16, 640 pixels, AdamW, initial learning rate 0.001, Tesla T4 GPU.
Environment: Google Colab, PyTorch 2.14.1+cu130, Ultralytics 8.4.250.
Dependencies: ultralytics, torch, torchvision, kagglehub, torchmetrics, pycocotools, numpy, pandas, matplotlib, Pillow, PyYAML, tqdm, OpenCV.

Evaluation: same 300 test images and 640-pixel input for both models. Six common categories: person (pedestrian and people merged), bicycle, car, motorcycle, bus, truck. Van and both tricycle classes excluded from shared evaluation. Precision and recall use confidence 0.25 and IoU 0.5. AP uses confidence 0.001, NMS IoU 0.7 and standard COCO AP detection limits (100). FPS is inference-only throughput. This is a shared-class subset evaluation, not an official VisDrone benchmark.

Reproduction: Open CV_Assignment_2_YOLOv8.ipynb in Colab, enable GPU and execute the dataset preparation, baseline evaluation, metric correction, training, fine-tuned evaluation and visualization cells in order. Use best.pt for inference without retraining. The notebook generates its own dataset YAML. Recovered CSVs retain displayed precision; graphs were recovered from notebook outputs. training_config.yaml reconstructs explicitly supplied training arguments, not the original complete args.yaml.

Demo: Windows PC running fine-tuned YOLOv8n on CPU, receiving a live Android IP Webcam stream pointed at prerecorded aerial traffic footage. The screen recording shows actual inference; the traffic scene itself is not live. On-screen FPS was not included.
