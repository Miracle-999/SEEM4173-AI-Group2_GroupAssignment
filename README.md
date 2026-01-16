# SEEM4173-AI-Group2_GroupAssignment

# Single-Layer Perceptron for Product Classification

## Project Overview
This project implements a single-layer perceptron to classify factory products as **ACCEPTABLE (1)** or **DEFECTIVE (0)** based on surface smoothness and edge alignment scores[cite: 79, 80]. It was developed as part of the **SEEM 4173** course[cite: 66].

## Key Features
- **Manual Calculation:** Step-by-step weight updates and epoch processing[cite: 73, 171].
- **Python Implementation:** Developed using only **NumPy** to demonstrate core algorithmic logic[cite: 97, 132].
- **Convergence Analysis:** Discussion on how learning rates and initial weights affect model performance[cite: 76, 110].

## Dataset
| Sample | Smoothness ($x_1$) | Alignment ($x_2$) | Target ($y$) |
|--------|------------------|------------------|------------|
| 1      | 1                | 1                | 1          |
| 2      | 1                | 0                | 1          |
| 3      | 0                | 1                | 0          |
| 4      | 0                | 0                | 0          |
[cite: 82]

## How to Run
1. Ensure you have Python and NumPy installed.
2. Run the script: `python code_groupXX.py`
