# Skin Lesion Segmentation – Classical Methods

This project focuses on the **segmentation of skin lesions (melanomas and nevi)** using **classical image processing techniques**, without deep learning. The work was carried out as part of the IM01 course at Télécom Paris.

The main objective is to build a pipeline that preprocesses dermoscopic images, removes common artifacts (such as hairs and black borders), and applies segmentation methods (mainly based on **Otsu’s thresholding** and morphological operations) to improve lesion detection.

This work was developed by **Miguel Ángel Rodríguez Fuentes** and **Judith Amigo**, under the supervision of **Pietro Gori**.

## 🎯 Objectives

* Understand the challenges of skin lesion segmentation for melanoma detection.
* Implement a **classical segmentation pipeline** using image processing methods.
* Remove common **artifacts** (hairs, dark borders) that hinder segmentation accuracy.
* Compare segmentation results on **melanomas** and **nevi** datasets.
* Evaluate performance using the **Dice Score**.

## 🛠️ Methods & Pipeline

1. **Initial Analysis with Otsu’s Thresholding**

   * Applied to raw images to highlight issues caused by artifacts.
   * Identified problems such as **hair interference**, **black circular borders**, and **low contrast lesions**.

2. **Preprocessing**

   * **Hair Removal**

     * Inspired by DullRazor method.
     * Used morphological **Black-Hat transform** to detect hairs.
     * Removed hairs using **inpainting algorithms** (`cv2.inpaint`).
   * **Black Border Correction**

     * Detected circular dark frames.
     * Replaced black pixels with the **average skin color** around the lesion to facilitate segmentation.

3. **Segmentation**

   * Performed with **Otsu’s thresholding** on selected **color channels**:

     * **Saturation channel** works well for lighter nevi.
     * **Value channel** gives stronger contrast for darker melanomas.
   * Applied **morphological operations** (erosion, dilation, opening, closing) to refine results.
   * Used **flood-fill** to fill holes inside the lesion.

4. **Evaluation**

   * Segmentation performance was measured using the **Dice Score**.
   * Average Dice Score improved to **0.89** after preprocessing and segmentation.
   * Particularly strong improvements for previously low-performing cases:

     * Nevi: from **0.0 → 0.76**
     * Melanomas: from **0.51 → 0.78**

## 📊 Results

* **Hair removal** significantly increased Dice Scores (example: from **0.41 → 0.81**).
* **Border correction** reduced false detections caused by black circular frames.
* **Channel-based segmentation** (Saturation & Value) allowed better adaptation depending on lesion type.
* Final pipeline achieved robust segmentation across most cases, though challenges remain for irregular lesion shapes or misleading ground truth masks.

## ✍️ Authors

* Miguel Ángel Rodríguez Fuentes
* Judith Amigo

Supervisor: Pietro Gori (Télécom Paris)