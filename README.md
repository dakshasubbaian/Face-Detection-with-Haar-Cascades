# **EX:12 – Face Detection with Haar Cascades**
## DEVELOPED BY:
## NAME: DAKSHA SUBBAIAN
## REGISTER NUMBER: 212223230036

## **Aim**

To write a Python program using OpenCV and Matplotlib to perform the following image processing operations:

i) Load and display grayscale images.\
ii) Perform face detection using Haar Cascades in static images.\
iii) Perform face detection in group images by adjusting detection parameters.\
iv) Perform eye detection in images with and without spectacles.

## **Software Required**

- Anaconda – Python 3.7 or above
- OpenCV library (`opencv-python==4.12.0.88`)
- NumPy library (`numpy`)
- Matplotlib library (`matplotlib`)
- Jupyter Notebook or Google Colab

## **Algorithm**

### **I) Load and Display Images**

- Step 1: Import the necessary packages: `numpy`, `cv2` and `matplotlib.pyplot`.
- Step 2: Load the three input images using `cv2.imread()` with flag `0` to convert them into grayscale.
- Step 3: Display the images using `plt.imshow()` with `cmap='gray'`.
- Step 4: Use `plt.show()` to visualize each image.

### **II) Load Haar Cascade Classifier for Face Detection**

- Step 1: Locate the pre-trained Haar Cascade XML file using `cv2.data.haarcascades`.
- Step 2: Load `haarcascade_frontalface_default.xml` using `cv2.CascadeClassifier()`.

### **III) Perform Face Detection in Images**

- Step 1: Define a function `detect_face()` that accepts an input image.
- Step 2: Create a copy of the input image using `img.copy()`.
- Step 3: Detect faces using `face_cascade.detectMultiScale()`.
- Step 4: Obtain the coordinates, width and height of each detected face.
- Step 5: Draw white rectangles around the detected faces with a thickness of 10 using `cv2.rectangle()`.
- Step 6: Return the processed image.
- Step 7: Apply the function to the image with spectacles and the group image.
- Step 8: Display the resulting images using Matplotlib.

### **IV) Perform Face Detection with Adjusted Parameters**

- Step 1: Define a function `adj_detect_face()` that accepts an input image.
- Step 2: Create a copy of the input image.
- Step 3: Apply `face_cascade.detectMultiScale()` with `scaleFactor=1.2` and `minNeighbors=5`.
- Step 4: Draw white rectangles around the detected faces with a thickness of 10.
- Step 5: Return the processed image.
- Step 6: Apply the function to the group image.
- Step 7: Display the resulting image and observe the detection performance.

### **V) Load Haar Cascade Classifier for Eye Detection**

- Step 1: Locate the pre-trained eye cascade XML file using `cv2.data.haarcascades`.
- Step 2: Load `haarcascade_eye.xml` using `cv2.CascadeClassifier()`.

### **VI) Perform Eye Detection in Images**

- Step 1: Define a function `detect_eyes()` that accepts an input image.
- Step 2: Create a copy of the input image using `img.copy()`.
- Step 3: Detect eyes using `eye_cascade.detectMultiScale()`.
- Step 4: Obtain the coordinates, width and height of each detected eye.
- Step 5: Draw white rectangles around the detected eyes with a thickness of 10.
- Step 6: Return the processed image.
- Step 7: Apply the function to images with and without spectacles.
- Step 8: Display the resulting images using `plt.imshow()` with `cmap='gray'`.
- Step 9: Observe the limitations of eye detection when the subject wears spectacles.

## **Program**
```
import numpy as np
import cv2
import matplotlib.pyplot as plt
%matplotlib inline

# Load grayscale images
model = cv2.imread('image_01.png', 0)
withglass = cv2.imread('image_02.png', 0)
group = cv2.imread('image_03.png', 0)

# Display original images
plt.imshow(model, cmap='gray')
plt.show()

plt.imshow(withglass, cmap='gray')
plt.show()

plt.imshow(group, cmap='gray')
plt.show()

# Load Haar Cascade for face detection
face_cascade = cv2.CascadeClassifier(
    cv2.data.haarcascades + 'haarcascade_frontalface_default.xml'
)

# Face detection function
def detect_face(img):
    face_img = img.copy()

    face_rects = face_cascade.detectMultiScale(face_img)

    for (x, y, w, h) in face_rects:
        cv2.rectangle(face_img, (x, y), (x+w, y+h),
                      (255, 255, 255), 10)

    return face_img

# Face detection in image with spectacles
result = detect_face(withglass)
plt.imshow(result, cmap='gray')
plt.show()

# Face detection in group image
result = detect_face(group)
plt.imshow(result, cmap='gray')
plt.show()

# Face detection with adjusted parameters
def adj_detect_face(img):
    face_img = img.copy()

    face_rects = face_cascade.detectMultiScale(
        face_img, scaleFactor=1.2, minNeighbors=5
    )

    for (x, y, w, h) in face_rects:
        cv2.rectangle(face_img, (x, y), (x+w, y+h),
                      (255, 255, 255), 10)

    return face_img

# Display adjusted face detection result
result = adj_detect_face(group)
plt.imshow(result, cmap='gray')
plt.show()

# Load Haar Cascade for eye detection
eye_cascade = cv2.CascadeClassifier(
    cv2.data.haarcascades + 'haarcascade_eye.xml'
)

# Eye detection function
def detect_eyes(img):
    face_img = img.copy()

    eyes = eye_cascade.detectMultiScale(face_img)

    for (x, y, w, h) in eyes:
        cv2.rectangle(face_img, (x, y), (x+w, y+h),
                      (255, 255, 255), 10)

    return face_img

# Eye detection without spectacles
result = detect_eyes(model)
plt.imshow(result, cmap='gray')
plt.show()

# Eye detection with spectacles
result = detect_eyes(withglass)
plt.imshow(result, cmap='gray')
plt.show()
```
## **Output**

<img width="537" height="520" alt="image" src="https://github.com/user-attachments/assets/545821b0-2305-45b4-bf35-c4fb72baf9b1" />

<img width="387" height="522" alt="image" src="https://github.com/user-attachments/assets/1d29a14b-5402-457a-9247-94bdeb363e52" />

<img width="538" height="515" alt="image" src="https://github.com/user-attachments/assets/5889eff7-2a27-4814-a4bb-1a627e190a38" />

<img width="387" height="516" alt="image" src="https://github.com/user-attachments/assets/ab2b31d7-83c9-42c8-a443-3347ee9049b4" />

<img width="540" height="517" alt="image" src="https://github.com/user-attachments/assets/a6dd2861-b28a-4c79-ac2f-f1754edfc975" />

<img width="542" height="520" alt="image" src="https://github.com/user-attachments/assets/c7ed6b57-5bef-4486-b99c-33d44c6d261b" />

<img width="540" height="512" alt="image" src="https://github.com/user-attachments/assets/9038dcbd-ec96-48a5-a127-7e13c8de9f8c" />

<img width="538" height="516" alt="image" src="https://github.com/user-attachments/assets/c33573cd-db4a-4f77-997d-1b006a5887e3" />

<img width="383" height="517" alt="image" src="https://github.com/user-attachments/assets/aae67321-9c21-4568-a721-5c59cf809ad9" />

## **Result**

Thus, the Python program for face and eye detection using Haar Cascade classifiers in OpenCV was implemented. Face detection, multiple-face detection, parameter adjustment and eye detection were performed on static images using OpenCV and Matplotlib.
