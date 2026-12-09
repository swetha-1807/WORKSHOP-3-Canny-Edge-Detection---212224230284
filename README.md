# WORKSHOP-3-Canny-Edge-Detection---212224230284

### NAME: SWETHA K
### REGISTER NUMBER: 212224230284

## Aim

To detect edges in an image using the Canny Edge Detection technique with OpenCV and display the original image and detected edges.

## Software Required

- Python

- Anaconda

- Jupyter Notebook

- OpenCV

- Matplotlib

## Algorithm

1. Import OpenCV and Matplotlib libraries.

2. Read the input image in grayscale format.

3. Apply Gaussian Blur to reduce noise in the image.

4. Apply the Canny Edge Detection algorithm using threshold values 50 and 150.

5. Create a figure to display the images.

6. Display the original grayscale image.

7. Display the detected edges.

8. Show both images using Matplotlib.

## Program

```
import cv2
import matplotlib.pyplot as plt

img = cv2.imread(r'C:\Users\admin\Downloads\my photo dipt.jpeg',cv2.IMREAD_GRAYSCALE)

blurred =cv2.GaussianBlur(img, (5,5),0)

edges = cv2.Canny(blurred, 50, 150) 

plt.figure(figsize=(10,5))
plt.subplot(121),plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')
plt.subplot(122),plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')
plt.show()

```
## Output

<img width="627" height="386" alt="Screenshot 2026-12-09 184929" src="https://github.com/user-attachments/assets/127e1881-1de3-4635-9797-374c223e37f5" />

## Result 

Thus, edge detection was successfully performed using the Canny Edge Detection algorithm in Python with OpenCV, and the detected edges were displayed.
