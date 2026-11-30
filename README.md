# Edge-detection-opencv

## Aim

To perform edge detection using Sobel, Roberts, Prewitt, Laplacian, and Canny edge detectors.

---

## Software Required

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (cv2)  
- NumPy  
- Matplotlib  

---

## ⚙️ Algorithm

### Step 1:
Import all the necessary modules for the program.

### Step 2:
Load an image using `cv2.imread()`.

### Step 3:
Convert the image to grayscale.

### Step 4:
Apply **Sobel operator** using OpenCV to detect edges.

### Step 5:
Apply **Prewitt operator** using custom kernels.

### Step 6:
Apply **Roberts operator** using custom kernels.

### Step 7:
Apply **Laplacian operator** using OpenCV.

### Step 8:
Apply **Canny edge detector** using OpenCV.

### Step 9:
Display all edge-detected images for comparison.

---

## Developed By

### Name:  Sasinthara S
### Reg. No:  212223110045

## Program 
```
import cv2
import numpy as np
import matplotlib.pyplot as plt

image = cv2.imread('img6.jpg')  # Replace with your image path
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
# Original Image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title('Original Image')
plt.axis('off')
(np.float64(-0.5), np.float64(1279.5), np.float64(719.5), np.float64(-0.5))

sobel_x = cv2.Sobel(gray_image, cv2.CV_64F, 1, 0, ksize=5)  # Sobel in x direction
sobel_y = cv2.Sobel(gray_image, cv2.CV_64F, 0, 1, ksize=5)  # Sobel in y direction
sobel_combined = cv2.magnitude(sobel_x, sobel_y)  # Combine both directions
plt.imshow(sobel_combined, cmap='gray')
plt.title('Sobel Edge Detection')
plt.axis('off')
(np.float64(-0.5), np.float64(1279.5), np.float64(719.5), np.float64(-0.5))

laplacian = cv2.Laplacian(gray_image, cv2.CV_64F)
plt.imshow(laplacian, cmap='gray')
plt.title('Laplacian Edge Detection')
plt.axis('off')
(np.float64(-0.5), np.float64(1279.5), np.float64(719.5), np.float64(-0.5))

canny_edges = cv2.Canny(gray_image, 50, 150)
plt.imshow(canny_edges, cmap='gray')
plt.title('Canny Edge Detection')
plt.axis('off')  
(np.float64(-0.5), np.float64(1279.5), np.float64(719.5), np.float64(-0.5))

```
---

## Output

<img width="516" height="320" alt="download" src="https://github.com/user-attachments/assets/cbea240c-8e6a-403b-9050-d2792e32f6d9" />

###  Sobel Edge Detector
- Detects edges in horizontal and vertical directions  
- Produces gradient-based edge map  

<img width="516" height="320" alt="download" src="https://github.com/user-attachments/assets/b597c5a2-fe54-4c6b-a7d6-2ba7bfe11023" />

###  Laplacian Edge Detector
- Detects edges using second-order derivatives  
- Highlights rapid intensity changes  

<img width="516" height="320" alt="download" src="https://github.com/user-attachments/assets/9f60f772-627a-433d-88c7-31aa835a1b33" />

###  Canny Edge Detector
- Multi-stage edge detection  
- Produces clean and thin edges  

<img width="516" height="320" alt="download" src="https://github.com/user-attachments/assets/b725805b-2d1d-4207-852c-3f2be6170da3" />

---

## Result

Thus, edges are successfully detected using Sobel, Prewitt, Roberts, Laplacian, and Canny edge detection techniques. Each method highlights edges differently based on gradient and intensity variations, improving feature extraction and analysis.
