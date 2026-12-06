# Workshop--1-Adding-Sunglasses-to-Your-Passport-Photo-Using-OpenCV-Completion-requirements
Sturdy Octo Disco is a fun project that adds sunglasses to photos using image processing.

Welcome to Sturdy Octo Disco, a fun and creative project designed to overlay sunglasses on individual passport photos! This repository demons

## Features:
- Detects the face in an image.
- Places a stylish sunglass overlay perfectly on the face.
- Works seamlessly with individual passport-size photos.
- Customizable for different sunglasses styles or photo types.

## Technologies Used:
- Python
- OpenCV for image processing
- Numpy for array manipulations

## How to Use:
1. Clone this repository.
2. Add your passport-sized photo to the `images` folder.
3. Run the script to see your "cool" transformation!

## Applications:
- Learning basic image processing techniques.
- Adding flair to your photos for fun.
- Practicing computer vision workflows.

## Program:

### Name: SANTHOSH G
### Reg.No: 212225100044

```python
# Import libraries
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Load the Face Image
faceImage = cv2.imread('image1.jpeg')
plt.imshow(faceImage[:,:,::-1]);plt.title("Face")

faceImage.shape

#resized_faceImage.shape
faceImage.shape

# Load the Sunglass image with Alpha channel
# (http://pluspng.com/sunglass-png-1104.html)
glassPNG = cv2.imread('sunglass.png',-1)
plt.imshow(glassPNG[:,:,::-1]);plt.title("glassPNG")

# Resize the image to fit over the eye region
glassPNG = cv2.resize(glassPNG,(320,150))
print("image Dimension ={}".format(glassPNG.shape))

# Separate the Color and alpha channels
glassBGR = glassPNG[:,:,0:3]
glassMask1 = glassPNG[:,:,3]

# Display the images for clarity
plt.figure(figsize=[15,15])
plt.subplot(121);plt.imshow(glassBGR[:,:,::-1]);plt.title('Sunglass Color channels');
plt.subplot(122);plt.imshow(glassMask1,cmap='gray');plt.title('Sunglass Alpha channel');

# Make a copy
#faceWithGlassesNaive = resized_faceImage.copy()
faceWithGlassesNaive = faceImage.copy()

# Replace the eye region with the sunglass image
x = 280
y = 250
w = 320
h = 150

faceWithGlassesNaive[y:y+h, x:x+w] = glassBGR

plt.imshow(faceWithGlassesNaive[...,::-1])


# Make the dimensions of the mask same as the input image.
# Since Face Image is a 3-channel image, we create a 3 channel image for the mask
glassMask = cv2.merge((glassMask1,glassMask1,glassMask1))

# Make the values [0,1] since we are using arithmetic operations
glassMask = np.uint8(glassMask/255)

# Make a copy
faceWithGlassesArithmetic = faceImage.copy()

# Get the eye region from the face image
eyeROI = faceWithGlassesArithmetic[y:y+h, x:x+w]

# Use the mask to create the masked eye region
maskedEye = cv2.multiply(eyeROI,(1-  glassMask ))

# Use the mask to create the masked sunglass region
maskedGlass = cv2.multiply(glassBGR,glassMask)

# Combine the Sunglass in the Eye Region to get the augmented image
eyeRoiFinal = cv2.add(maskedEye, maskedGlass)

# Display the intermediate results
plt.figure(figsize=[20,20])
plt.subplot(131);plt.imshow(maskedEye[...,::-1]);plt.title("Masked Eye Region")
plt.subplot(132);plt.imshow(maskedGlass[...,::-1]);plt.title("Masked Sunglass Region")
plt.subplot(133);plt.imshow(eyeRoiFinal[...,::-1]);plt.title("Augmented Eye and Sunglass")

# Replace the eye ROI with the output from the previous section
faceWithGlassesArithmetic[y:y+h, x:x+w] = eyeRoiFinal

# Display the final result
plt.figure(figsize=[20,20]);
plt.subplot(121);plt.imshow(faceImage[:,:,::-1]); plt.title("Original Image");
plt.subplot(122);plt.imshow(faceWithGlassesArithmetic[:,:,::-1]);plt.title("With Sunglasses");



```
## Output:
### 1.Original image:
<img width="427" height="290" alt="image" src="https://github.com/user-attachments/assets/07adebfe-1542-4f2e-ae18-95583a14185d" />

### 2.Glass:
<img width="411" height="198" alt="image" src="https://github.com/user-attachments/assets/6c1a0819-d0e9-40c7-98cd-64b48556c212" />

### 3.Glass color channel:
<img width="665" height="182" alt="image" src="https://github.com/user-attachments/assets/2023468d-64be-411e-8caa-ac6024f208d2" />

### 4.Face With Glass:
<img width="391" height="281" alt="image" src="https://github.com/user-attachments/assets/c806dd4b-fc5c-467d-abc1-927ce8c38749" />

### 5.Eye and glass region:
<img width="703" height="149" alt="image" src="https://github.com/user-attachments/assets/7083d7ff-add3-48ad-a766-2133fb706386" />

### 6.Final image with glass:
<img width="713" height="396" alt="image" src="https://github.com/user-attachments/assets/0cfcba9a-3600-45a3-a078-bf1246636360" />

## Result:
Thus, the creative project designed to overlay sunglasses on individual passport size photo has been successfully executed.
