# FaceRecognition
This project implements a real-time face recognition and authentication system using a pretrained FaceNet model for face embedding extraction and MTCNN for face detection and alignment. The system performs identity verification by comparing facial embeddings generated from live webcam input with enrolled reference images.

The focus of this project is on system integration, authentication workflow, and deployment rather than training a deep learning model from scratch.

## Key Features
- Real-time face detection using MTCNN
- Face embedding extraction using pretrained FaceNet
- Identity matching using Euclidean distance
- OTP-based authentication workflow
- Graphical User Interface (GUI) using Tkinter
- Webcam-based live face recognition

## Technologies Used
- Python 3.7
- TensorFlow 1.15
- OpenCV
- Scikit-learn
- MTCNN
- FaceNet (pretrained model)


## Inspiration
Models, training code and inspriation can be found in the [facenet](https://github.com/davidsandberg/facenet) repository.
[Multi-task Cascaded Convolutional Networks](https://kpzhang93.github.io/MTCNN_face_detection_alignment/index.html) are used for facial and landmark detection while an [Inception Resnet](https://arxiv.org/abs/1602.07261) is used for ID classification.
A direct link to the pretrained Inception Resnet model can be found [here](https://drive.google.com/file/d/0B5MzpY9kBtDVZ2RpVDYwWmxoSUk).

## How to
Get the [model from facenet](https://drive.google.com/file/d/0B5MzpY9kBtDVZ2RpVDYwWmxoSUk) and setup your id folder.
The id folder should contain subfolders, each containing at least one image of one person. The subfolders should be named after the person in the folder since this name is used as output when a match is found.

E.g. id folder named `ids` containing subfolders `Adam` and `Eve`, each containing images of the respective person.

```bash
├── ids
│   ├── Adam
│   │   ├── Adam0.png
│   │   ├── Adam1.png
│   ├── Eve
│   │   ├── Eve0.png
```

Visualization hotkeys:
*   l - toggle facial landmarks
*   b - toggle bounding box
*   i - toggle id
*   f - toggle frames per second
*   s - save image face detections to id folder

![alt text](https://github.com/VenkateshArvind)