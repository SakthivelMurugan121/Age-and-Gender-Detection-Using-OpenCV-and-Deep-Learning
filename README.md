# Age and Gender Detection Using OpenCV and Deep Learning

## Project Overview
This project is a real-time Age and Gender Detection system developed using OpenCV and Deep Learning models. The system detects human faces from images or webcam input and predicts the approximate gender and age group of the detected person.

The project uses pretrained deep learning models trained on the Adience dataset for accurate age-group and gender classification under real-world imaging conditions.

---

## Objective
To build a gender and age detector that can approximately predict the gender and age group of a person from an image or live webcam feed using Deep Learning and Computer Vision techniques.

---

## Features
- Real-time face detection using OpenCV DNN
- Gender prediction (Male / Female)
- Age group classification
- Webcam and image input support
- Deep Learning-based prediction
- Real-time bounding box visualization
- Supports live video analysis

---

## Novelty
- Implemented real-time face detection using OpenCV DNN module.
- Integrated pretrained deep learning models for simultaneous age and gender prediction.
- Applied blob preprocessing for improved facial feature extraction.
- Supported both webcam-based live detection and image-based prediction.
- Used classification-based age prediction instead of regression for improved reliability.
- Performed prediction under real-world conditions such as varying lighting, pose, and facial expressions.

---

## Technologies Used
- Python
- OpenCV
- Deep Learning
- NumPy
- Computer Vision

---

## Dataset
The pretrained models were trained using the Adience dataset.

### Dataset Description
The Adience dataset contains face images collected under real-world conditions including:
- Different lighting conditions
- Various poses and expressions
- Occlusions and noise
- Real-world facial appearance variations

### Dataset Details
- Total Images: 26,580
- Subjects: 2,284
- Age Groups: 8 categories
- Dataset Size: Approximately 1 GB

### Dataset Link
https://www.kaggle.com/datasets/ttungl/adience-benchmark-gender-and-age-classification

---

## Predicted Classes

### Gender Classes
- Male
- Female

### Age Classes
- (0 – 2)
- (4 – 6)
- (8 – 12)
- (15 – 20)
- (25 – 32)
- (38 – 43)
- (48 – 53)
- (60 – 100)

---

## Project Structure

```bash
Gender-and-Age-Detection/
│
├── age_gender_detection.py
├── README.md
├── requirements.txt
```

---

## requirements.txt

```text
opencv-python
numpy
```

---

## Model Files
Download the following pretrained model files:
- age_net.caffemodel
- gender_net.caffemodel
- opencv_face_detector.pbtxt
- opencv_face_detector_uint8.pb

---

## How to Run

### Using Webcam
```bash
python age_gender_detection.py
```

### Using Image
```bash
python age_gender_detection.py --image sample.jpg
```

---

## Working Procedure
1. Capture image/frame from webcam or input image.
2. Detect face using OpenCV DNN face detector.
3. Extract detected face region.
4. Preprocess image using blobFromImage().
5. Predict gender using pretrained gender model.
6. Predict age group using pretrained age model.
7. Display prediction results on screen.

---

## Output
The system displays:
- Detected face bounding box
- Predicted gender
- Predicted age group

Example:
```text
Male, (25-32)
Female, (15-20)
```

---

## Future Improvements
- Emotion detection integration
- Face recognition integration
- Real-time analytics dashboard
- Mobile application deployment
- Multiple face tracking

---

## Author
Sakthivel M

GitHub:
https://github.com/SakthivelMurugan121
