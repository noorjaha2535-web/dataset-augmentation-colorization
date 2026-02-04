# dataset-augmentation-colorization
# Dataset Augmentation to Improve Colorization

## Task Number
Task 4

## Author
Mehkaan Anjum  

## Company
Elevance Skills  

---

## Program Description
This program demonstrates how **dataset augmentation techniques** can be used to **improve the colorization of grayscale images**.  
A grayscale image is taken as input, augmented using multiple transformations, and then colorized using a realistic color enhancement approach.  
The program displays a **before and after comparison** to clearly show the improvement.

---

## Objective of the Program
- To perform dataset augmentation on grayscale images  
- To enhance the visual appearance of grayscale images through colorization  
- To demonstrate the effect of augmentation using before and after results  

---

## Input Description
- **Input Type:** Grayscale (Black & White) Image  
- **Image Format:** JPG or PNG  
- **Number of Inputs:** One image  

---

## Output Description
The program generates the following outputs:
1. Original grayscale image  
2. Image before augmentation  
3. Image after dataset augmentation and colorization  

This comparison proves that augmentation improves the visual quality of the image.

---

## Dataset Augmentation Techniques Used
The following augmentation techniques are applied in the program:

- **Rotation:** Slightly rotates the image to create variation  
- **Horizontal Flip:** Mirrors the image horizontally  
- **Brightness Adjustment:** Changes image brightness to generate new samples  

These techniques increase dataset diversity without collecting new images.

---

## Colorization Method Used🔴
- The grayscale image is converted into **LAB color space**
- The color channels (`a` and `b`) are enhanced
- The image is converted back to RGB format
- This produces a **natural-looking colorized image**

---

## Libraries Used in the Program
Tools🛠️
- Python  
- OpenCV  
- NumPy  
- Matplotlib  
- PIL (Python Imaging Library)  
- TorchVision  

---

## Program Flow
1. Upload a grayscale image  
2. Apply dataset augmentation  
3. Convert the augmented image for colorization  
4. Enhance color channels  
5. Display before and after comparison  

---

## Result
The output clearly shows that the colorized image after augmentation appears more visually enhanced than the original grayscale image.

---

## Conclusion
This program successfully demonstrates that **dataset augmentation improves the colorization of grayscale images**.  
The approach is simple, effective, and suitable for academic and internship-level evaluation.

---

## Submission Status
- Task Requirement: Completed  
- Output Verified: Yes  
