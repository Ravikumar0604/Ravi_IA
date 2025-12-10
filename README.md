## SVM Kernel Comparison on a Nonlinear Synthetic Dataset

This repository contains the complete materials for the assignment “SVM Kernel Comparison,” in which three Support Vector Machine kernels — Linear, RBF, and Polynomial — are trained and evaluated on a nonlinear 2D synthetic dataset. The goal is to demonstrate how kernel choice influences model behaviour, classification performance, and decision-boundary geometry.

## 1. Project Objectives

• Compare the behaviour of different SVM kernels
• Visualise the learned decision boundaries in 2D
• Evaluate models using accuracy, precision, recall, and F1-score
• Analyse confusion matrices and error patterns
• Discuss the theoretical reasons behind kernel performance differences

## 2. Dataset Description

The dataset used is a synthetic two-class dataset generated with the make-moons function. A total of 1,000 samples were created with added noise to ensure nonlinear separability.

Training samples: 700
Test samples: 300
Number of features: 2
Number of classes: 2

This dataset is ideal for kernel comparison because its curved shape cannot be separated with a straight line, highlighting the limitations of a linear kernel and the strengths of nonlinear ones.

## 3. Requirements

The project requires Python and standard machine-learning libraries such as NumPy, scikit-learn, Matplotlib, and Seaborn. Any modern Python environment (Jupyter, Google Colab, VS Code, etc.) can run the notebook.

## 4. How to Run the Notebook

Open the file named svm_kernel_comparison.ipynb and run all cells from top to bottom.
Running the notebook will:

• Generate the dataset
• Train SVM models for all three kernels
• Produce decision-boundary plots
• Display confusion matrices
• Output numerical performance metrics
• Generate a summary comparison table

All figures used in the report can be reproduced within the notebook.

## 5. Repository Structure

Ravi_IA.ipynb — main notebook
tutorial.pdf — full written tutorial
figures/ — folder containing all exported images
README.md — project documentation
LICENSE — recommended MIT license

## 6. Results Summary

The RBF kernel achieved clearly superior predictive performance across all metrics.
Key test results:

Linear kernel: accuracy 0.8867, F1-score 0.8836
RBF kernel: accuracy 0.9633, F1-score 0.9630
Polynomial kernel: accuracy 0.8800, F1-score 0.8784

The RBF kernel best captures the dataset’s curved structure. The linear kernel underfits due to its rigid boundary, while the polynomial kernel provides moderate improvement but still lacks full flexibility.

## 7. Accessibility Considerations

• All plots use colour-blind-friendly palettes
• High-contrast labels and axes improve readability
• Alt-text descriptions accompany all figures in the tutorial
• Headings follow a consistent hierarchy for screen-reader compatibility
• Tables can be interpreted without colour

## 8. License

The project is distributed under the MIT License, permitting reuse and modification with attribution.

## 9. Acknowledgements

scikit-learn developers
Researchers in SVM and kernel theory (Cortes, Vapnik, Schölkopf, Smola)
Course instructors and teaching team
