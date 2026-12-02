# 01AI0511 – Artificial Intelligence Lab
## Introduction

This repository contains my Artificial Intelligence Lab practical programs developed using Python.

These practicals help us understand how Artificial Intelligence works and how it solves different real-world problems using searching algorithms, logical reasoning, planning and machine learning.

## List of Practicals

| Practical No. | Practical Name | Technique Used |
|---|---|---|
| 4 | Tic-Tac-Toe Game | Minimax and Alpha-Beta Pruning |
| 5 | Laptop Troubleshooting | Rule-Based Expert System |
| 6 | Map Colouring | CSP and Backtracking |
| 7 | Disease Diagnosis (Flu vs Cold) | Naive Bayes |
| 8 | Spam Message Classification | Multinomial Naive Bayes |
| 9 | Blocks World Planning | STRIPS Planning |
| 10 | Grid World | Value Iteration (MDP) |
| 11 | West is a Criminal | Forward Chaining |
| 12 | Iris Flower Classification | k-NN, Decision Tree and Naive Bayes |

## Practical Details

### Practical 4 – Tic-Tac-Toe Game

- Developed a Tic-Tac-Toe game using Python.
- AI plays against a human player.
- Used Minimax to find the best move.
- Used Alpha-Beta Pruning to reduce unnecessary calculations.
- Result: AI plays optimally and never loses.

### Practical 5 – Laptop Troubleshooting Expert System

- Developed a system to identify laptop problems.
- The user answers three Yes/No questions.
- The system provides solutions based on the answers.
- Example: Check the charger if the laptop does not turn on.

### Practical 6 – Map Colouring

- Used three colours to colour four regions.
- Neighbouring regions cannot have the same colour.
- Used Constraint Satisfaction Problem (CSP) and Backtracking.

**Example Output:**
```text
A = Red
B = Green
C = Blue
D = Red
```

### Practical 7 – Disease Diagnosis

- Developed a system to identify Flu or Cold.
- Used Bernoulli Naive Bayes.
- The system checks symptoms and predicts the disease.
- Used the Scikit-learn library.

### Practical 8 – Spam Message Classification

- Developed a system to identify spam messages.
- Classifies messages as Spam or Not Spam.
- Used CountVectorizer and Multinomial Naive Bayes.
- Also studied AI ethics, fairness, privacy and explainability.

### Practical 9 – Blocks World Planning

- Developed a system to arrange blocks in the required order.
- Used STRIPS and Goal-Stack Planning.
- The system moves blocks according to the given goal.

**Example Plan:**
```text
1. MOVE(B -> C)
2. MOVE(C -> Table)
3. MOVE(A -> B)
```

### Practical 10 – Value Iteration (Grid World)

- Created a 4×4 Grid World.
- The agent moves towards the goal.
- It avoids obstacles and dangerous positions.
- Used Markov Decision Process (MDP) and Value Iteration.
- Result: Found the optimal values and policy.

### Practical 11 – Logical Inference (West is a Criminal)

- Used logical rules to determine whether West is a criminal.
- Applied Forward Chaining.
- The system checks facts and applies rules to reach a conclusion.
- Result: Derived `criminal(West)`.

### Practical 12 – Iris Flower Classification

- Used the Iris flower dataset.
- Compared three Machine Learning algorithms:
  1. k-Nearest Neighbours (k-NN)
  2. Decision Tree
  3. Gaussian Naive Bayes

**Accuracy Results:**

| Algorithm | Accuracy |
|---|---|
| k-NN | 91.11% |
| Decision Tree | 97.78% |
| Gaussian Naive Bayes | 91.11% |

Result: Decision Tree achieved the highest accuracy of 97.78%.

## Requirements

- Python 3.8 or above
- Jupyter Notebook or Google Colab
- Scikit-learn library

## Installation

Install the required library using:

```bash
pip install scikit-learn
```

## How to Run

**For Python programs:**

```bash
python practical-10-value-iteration/value_iteration.py
```

**For Jupyter Notebook programs:**

```bash
jupyter notebook
```

Open the required practical notebook and run the cells.

## Concepts Covered

- Minimax Algorithm
- Alpha-Beta Pruning
- Expert Systems
- Constraint Satisfaction Problems
- Backtracking
- Naive Bayes
- Text Classification
- STRIPS Planning
- Markov Decision Process
- Value Iteration
- Forward Chaining
- Machine Learning
- k-Nearest Neighbours
- Decision Trees
- AI Ethics and Explainability

## Conclusion

This repository contains nine Artificial Intelligence Lab practicals from Practical 4 to Practical 12.

These practicals provide hands-on experience with different AI techniques and help us understand how Artificial Intelligence can be used to solve real-world problems.
## Author
Pantham Mani Sai (92400118932)

