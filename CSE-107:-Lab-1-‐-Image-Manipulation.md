# CSE107-Lab1-VDL
Lab 1: Simple Image Manipulation in Python

## Course Information
**School:** University of California, Merced

**Course:** CSE 107 - Introduction to Digital Image Processing

**Professor:** Shawn Newsam

**Term:** Fall 2026

**Course Description:** Overview of digital image processing including visual perception, image formation, spatial transformations, image enhancement, color image representations and processing, edge detection, image segmentation, and morphological image processing.

**Date of Assignment:** Sep 28, 2026

**Lab Grade:** 9/10

**Comments:** Task1 Question1 and Question2 both answer 221 but correct answer is 211 [-1pts]

---
## Overview

This lab focuses on performing basic digital image processing operations using Python, NumPy, and Pillow (PIL). The objective is to understand how digital images are represented as pixel matrices and how mathematical operations can be applied to manipulate grayscale images.

The project explores image rotation, grayscale conversion, pixel intensity analysis, image inversion, and gradient generation. The program processes image files, performs pixel-level calculations, and generates modified images for visual comparison. Through this exercise, I gained experience with Python programming, multidimensional arrays, image manipulation, numerical operations, and fundamental digital image processing techniques.

---

## Private Repository Structure

The original private workspace consists of the following components:

* `Task1.py` — Implements grayscale image processing, pixel intensity analysis, and image rotation.
* `Task2.py` — Processes grayscale images and generates inverted images using a custom function.
* `Task3.py` — Generates a grayscale gradient image and calculates average pixel intensity.
* `MyImageFunctions.py` — Contains a reusable function for grayscale image inversion.
* `Task_example.py` — Demonstrates image loading, grayscale conversion, and image cropping.
* `Beginnings.jpg`, `Tree.tif` — Original images used for processing and analysis.
* `clockwise.jpg`, `counterclockwise.jpg` — Generated images demonstrating rotation operations.
* `Tree_inv.tif`, `gradient.tif` — Generated images demonstrating inversion and gradient creation.
* `Lab 1 Report.docx` — Documents the experimental results, observations, and image comparisons.
* `Lab1_combined.pdf` — Contains the combined lab submission and supporting documentation.

---

## Architectural Breakdown

1. Image Loading & Grayscale Processing (`Task1.py`, `Task_example.py`)

The program loads digital images and converts them into grayscale pixel matrices for numerical processing.
    * **Key Challenge:** Understanding how images are represented as multidimensional arrays and accessing individual pixel values.
    * **Design Choice:** Used Pillow for image loading and grayscale conversion, along with NumPy arrays for pixel-level operations.

2. Pixel Analysis & Image Rotation (`Task1.py`)

The program analyzes grayscale pixel intensities and generates rotated versions of an image.
    * **Key Challenge:** Correctly repositioning pixel values while preserving image dimensions and intensity information.
    * **Design Choice:** Applied nested loops and matrix indexing to perform clockwise and counterclockwise rotations.

3. Image Inversion (`Task2.py`, `MyImageFunctions.py`)

The program creates a grayscale negative image by transforming the intensity values of individual pixels.
    * **Key Challenge:** Applying consistent intensity transformations while maintaining valid grayscale values.
    * **Design Choice:** Used a reusable Python function and NumPy arrays to process pixel intensities and generate an inverted image.

4. Gradient Generation & Statistical Analysis (`Task3.py`)

The program generates a grayscale gradient and calculates its average pixel intensity.
    * **Key Challenge:** Producing a smooth intensity transition and accurately calculating statistical values.
    * **Design Choice:** Used matrix initialization, nested loops, and arithmetic operations to generate and analyze grayscale pixel data.

5. Image Visualization & Documentation (`Lab 1 Report.docx`)

The project includes generated images and a written report documenting the results of each processing task.
    * **Key Challenge:** Verifying that image transformations produce the expected visual and numerical results.
    * **Design Choice:** Used Pillow image visualization, saved output files, and numerical comparisons to evaluate processing results.

---

## Clean Code Sample (Sanitized Concept)

The following simplified example demonstrates basic grayscale pixel representation using NumPy without revealing the project's original image manipulation algorithms.

```python
import numpy as np

# Generic grayscale pixel matrix
pixels = np.array([
    [0, 50, 100],
    [150, 200, 255]
], dtype=np.uint8)

print("Image dimensions:", pixels.shape)
print("Average intensity:", np.mean(pixels))
```

---

## Key Technical Takeaways

* **Pillow (PIL):** Practiced loading, converting, displaying, and saving digital images.
* **Grayscale Images:** Learned how pixel intensity values represent brightness in grayscale images.
* **Image Rotation & Inversion:** Explored matrix indexing techniques for rotating images while preserving pixel information and applied intensity transformations to generate grayscale negative images.
* **Gradient Generation:** Learned how to create synthetic images with gradually changing pixel intensities.

---