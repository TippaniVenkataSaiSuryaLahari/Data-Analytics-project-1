# Image-Captioning
 #  Image Captioning & Segmentation using Deep Learning

This project integrates two powerful AI tasks:
- **Image Captioning** using BLIP (from HuggingFace)
- **Image Segmentation** using Mask R-CNN (from TorchVision)

##  Features
- Upload an image via Streamlit
- Get an AI-generated caption
- See pixel-wise segmentation of detected objects

##  Models Used
- [BLIP - Salesforce](https://huggingface.co/Salesforce/blip-image-captioning-base)
- [Mask R-CNN](https://pytorch.org/vision/stable/models/generated/torchvision.models.detection.maskrcnn_resnet50_fpn.html)

##  Tech Stack
- Python, PyTorch, HuggingFace Transformers
- Streamlit (for web UI)
- OpenCV, PIL, Matplotlib

## 📁 Folder Structure
├── app/ # Streamlit App
├── images/ # Test images
├── notebooks/ # Development notebooks
├── requirements.txt
├── README.md


