# 2D Object Manipulation Using Matrices and Determinants

A Python and NumPy computational linear algebra notebook demonstrating how 2D geometric objects are represented as vertex matrices and transformed using $2 \times 2$ transformation matrices, determinants, and matrix inverses.

## Overview
In 2D computer graphics and game engines, shapes are stored as coordinate matrices and manipulated via matrix multiplication ($P_{\text{new}} = A \cdot P$). This notebook models a composite 2D house (`walls` and `roof`) and evaluates how linear transformations affect its area, orientation, and invertibility.

## Experiments & Mathematical Concepts
* **Scaling:** Demonstrates uniform and non-uniform scaling ($S$), verifying that $\vert{}\det(S)\vert{} = s_x \cdot s_y$ matches the exact polygon area scaling factor via the shoelace formula.
* **Rotation:** Rotates the object counterclockwise by $45^\circ$ ($R(\theta)$), proving area and orientation preservation ($\det(R) = +1$).
* **Reflection:** Mirrors the shape across the $x$-axis ($F$), illustrating orientation reversal ($\det(F) = -1$) and involution ($F \cdot F = I$).
* **Invertible Transformations & Recovery:** Applies an arbitrary non-singular transformation ($\det(A) = 5$) and recovers the original coordinates using $A^{-1}$ with floating-point precision ($\sim 10^{-16}$ error).
* **Singular Collapse:** Demonstrates dimensional collapse onto the line $y = 2x$ using a singular matrix ($\det(Z) = 0$), proving permanent information loss and non-invertibility.
* **Non-Commutativity:** Visually contrasts $R \cdot S$ (scale then rotate) against $S \cdot R$ (rotate then scale) to demonstrate why matrix multiplication order matters.

## Tech Stack & Usage
* **Language & Libraries:** Python 3, NumPy, Matplotlib, Jupyter Notebook
* **Run Locally:**
  ```bash
  pip install numpy matplotlib jupyter
  jupyter notebook 2D_Matrix_Transformations.ipynb
