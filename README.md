# 👁️ Computer Vision: Analytical Pipelines & Image Processing
The following documentation details the implementation of image manipulation, morphological cleanup, and perspective correction across two distinct assignments.

# 📸 Assignment 1: Image Basics & Geometric Transforms
File: Assignment1CV (1).ipynb

This project establishes the foundational mechanics of pixel manipulation and spatial interpolation.  

1. Metadata & Pixel Analysis
- Dimensionality: The script utilizes image.shape to extract the height, width, and channel count (RGB).  

- Dynamic Range: Maximum and minimum pixel values are calculated using NumPy (np.max, np.min) to assess the exposure and contrast levels of the source image.  

- Grayscale Conversion: Color information is discarded to focus on intensity values, reducing the data's dimensionality from 3D to 2D.

2. Spatial Interpolation Comparison
The assignment compares two primary methods for resizing an image to 50% of its original dimensions:  

- Nearest Neighbor (INTER_NEAREST): Assigns the value of the single closest pixel to the new coordinate. This is computationally efficient but results in significant "aliasing" (jagged edges).  

- Bilinear Interpolation (INTER_LINEAR): Calculates a weighted average of the 2x2 neighborhood of pixels. This produces a smoother result, better suited for natural photographs like the lighthouse.

# 📑 Assignment 2: Morphological Processing & Document Scanning
File: Assignment2CV.ipynb

This assignment addresses real-world noise and perspective distortion through advanced pre-processing and morphological operations.  

1. Noise Suppression and Binarization
- Gaussian Blur: A 5x5 kernel is applied to the grayscale image. This acts as a low-pass filter, removing high-frequency noise that could cause false positives during edge detection.  

- Adaptive Thresholding: Unlike global thresholding (Otsu), cv2.adaptiveThreshold calculates the optimal threshold for small regions (11x11 blocks) using a Gaussian-weighted sum. This is essential for documents with shadows or uneven lighting.

2. Morphological Cleanup (Structural Integrity)
- Closing Operator: The pipeline applies Morphological Closing (Dilation followed by Erosion) using a rectangular kernel.  

- Function: This operation fills small holes within the receipt and, crucially, connects broken lines in the document border. This ensures the subsequent contour search can find a single, closed quadrilateral.

3. Quadrilateral Detection & Perspective Warping
- Canny Edge Detection: Identifies sharp intensity gradients in the morphologically cleaned image.  

- Contour Analysis: The algorithm identifies the largest 4-point contour, approximating the receipt's boundary.  

- Homography (Warp Perspective): A transformation matrix is calculated to map the four skewed corners of the receipt into a perfectly rectangular top-down view, effectively "scanning" the document.

