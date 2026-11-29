# Implementation of Erosion and Dilation Using OpenCV

## Aim

To write a Python program using OpenCV to perform morphological operations such as Erosion and Dilation on an image.

The program performs the following operations:

- Image Erosion
- Image Dilation

## Software Used

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## Algorithm

### Step 1:

Import the required libraries: OpenCV and Matplotlib.

### Step 2:

Load the input image using OpenCV's `cv2.imread()` function.

### Step 3:

Convert the original image from BGR to RGB format.

### Step 4:

Display the original image.

### Step 5:

Create a rectangular structuring element (kernel) of size 5 × 5.

### Step 6: Image Erosion

- Apply the erosion operation using the created kernel.
- Remove pixels from the boundaries of foreground objects.
- Display the eroded image.

### Step 7: Image Dilation

- Apply the dilation operation using the same kernel.
- Add pixels to the boundaries of foreground objects.
- Display the dilated image.

### Step 8:

Compare the original, eroded, and dilated images.

## Program

```python
import cv2
import matplotlib.pyplot as plt

img = cv2.imread("nature.png")
plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis("off")
plt.show()


kernel = cv2.getStructuringElement(cv2.MORPH_RECT, (5, 5))
erosion = cv2.erode(img, kernel, iterations=1)
plt.imshow(erosion, cmap="gray")
plt.title("Original Image")
plt.title("Image Erosion")
plt.axis("off")
plt.show()


kernel = cv2.getStructuringElement(cv2.MORPH_RECT, (5, 5))
dilation = cv2.dilate(img, kernel, iterations=1)
plt.imshow(dilation, cmap="gray")
plt.title("Original Image")
plt.title("Image Dilation")
plt.axis("off")
plt.show()
```

## Developed By

### Name:JEYAARIKARAN P

### Register No:212224240064

## Output

### Original Image

<img width="531" height="377" alt="image" src="https://github.com/user-attachments/assets/effc57b1-7856-44f2-b607-51945398da31" />


### Erosion

<img width="555" height="381" alt="image" src="https://github.com/user-attachments/assets/470025a4-74d8-40be-b741-31eeb3e43e72" />


### Dilation

<img width="555" height="380" alt="image" src="https://github.com/user-attachments/assets/26bb6607-5e2a-4a51-bb1b-3472cf3d2755" />


## Result

Thus, the morphological operations **Erosion** and **Dilation** are successfully implemented using OpenCV.
