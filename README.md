01AI0511 – Artificial Intelligence Lab

Author: P.Mani Sai(Enrollment No. 92400118932)

This repository contains my lab work for the Artificial Intelligence Lab course (01AI0511). Each practical is implemented in Python and covers a core AI topic: adversarial search, expert systems, constraint satisfaction, probabilistic reasoning, applied AI and ethics, planning, reinforcement learning, logical inference and supervised learning.

Table of Contents
#	Practical	Technique	Folder
4	Tic-Tac-Toe game-playing agent	Minimax + Alpha-Beta Pruning	practical-04-minimax-alpha-beta
5	Laptop troubleshooting expert system	Rule-based (IF-THEN) inference	practical-05-expert-system
6	Map colouring	CSP – Backtracking + consistency checking	practical-06-csp-map-coloring
7	Disease diagnosis (Flu vs Cold)	Bernoulli Naive Bayes classifier	practical-07-bayesian-classifier
8	Spam message classifier	Multinomial Naive Bayes + ethics notes	practical-08-mini-ai-app
9	Blocks World planner	STRIPS / Goal-Stack Planning	practical-09-strips-planning
10	4×4 stochastic Grid World	Value Iteration (MDP)	practical-10-value-iteration
11	"West is a criminal" reasoning	Forward chaining on Horn clauses	practical-11-logic-inference
12	Iris classification comparison	k-NN vs Decision Tree vs Naive Bayes	practical-12-model-comparison
Practical Summaries
Practical 4 – Game-Playing Agent (Minimax + Alpha-Beta Pruning)

A Tic-Tac-Toe agent that plays optimally. The AI plays X (maximiser) and the human plays O (minimiser). Minimax scores terminal states (+1 AI win, −1 human win, 0 draw), and alpha-beta pruning cuts branches that cannot affect the final decision.

Key functions: show_board, winner, empty_boxes, minimax, best_move, play_game
Result: against a human player the AI never loses; the sample game ended in a draw.
Practical 5 – Rule-Based Expert System

A laptop troubleshooting advisor built from IF-THEN rules. The user answers three yes/no questions (does it turn on, does the internet work, is it slow) and the system returns advice such as checking the charger, restarting the router or closing unused programs.

Practical 6 – Constraint Satisfaction Problem (Map Colouring)

Colours a 4-region map (A, B, C, D) with 3 colours so that no two adjacent regions share a colour, using recursive backtracking and an is_consistent check.

A = Red, B = Green, C = Blue, D = Red
Practical 7 – Probabilistic Classifier (Naive Bayes Diagnosis)

Uses scikit-learn's BernoulliNB on binary symptom data to classify a patient as Flu or Cold, and uses predict_proba to inspect the class probabilities behind each prediction.

Practical 8 – Mini-AI Application: Spam Classifier

A text classifier built with CountVectorizer (bag-of-words) and MultinomialNB that labels messages as Spam or Not Spam, with an interactive input for testing new messages.

Ethics & explainability considerations

Fairness / bias: the model learns only from its training data; a small or unrepresentative dataset can cause legitimate messages to be flagged as spam.
Privacy: real email or message data contains personal information and must be collected, stored and used with consent.
Explainability: Naive Bayes is transparent – predictions can be traced to individual word probabilities, which makes decisions easy to audit.
Accountability: false positives (blocking real messages) should be reviewable by a human.
Practical 9 – STRIPS / Goal-Stack Planning (Blocks World)

Solves a 3-block problem (initial: C on A; A, B on table → goal: A on B on C) using a MOVE(block, dest) operator with preconditions and effects. The planner pushes unmet preconditions (e.g. CLEAR(A)) onto the goal stack and prints a full trace.

Plan: 1. MOVE(B -> C)   2. MOVE(C -> Table)   3. MOVE(A -> B)
Practical 10 – Value Iteration (Grid World MDP)

Computes the optimal value function and policy for a 4×4 stochastic grid world with a goal (+1), a pit (−1), a wall and a step reward of −0.04.

Transition model: 0.8 intended direction, 0.1 slip to each perpendicular direction
Parameters: γ = 0.9, θ = 1e-4
Converges in 19 iterations; the policy is printed as direction arrows.
Practical 11 – Logical Inference (Forward Chaining)

Represents the classic "West is a criminal" problem as Horn clauses and uses a forward-chaining engine to derive criminal(West) in two iterations.

missile(x) -> weapon(x)
enemy(x, America) -> hostile(x)
american(x) & weapon(y) & sells(x,y,z) & hostile(z) -> criminal(x)
Practical 12 – Comparing Learning Models on Iris

Compares three classifiers on the Iris dataset (stratified 70/30 split):

Model	Test Accuracy
k-NN (k = 5, scaled features)	0.9111
Decision Tree (max_depth = 3)	0.9778
Gaussian Naive Bayes	0.9111

The Decision Tree performed best on this split; all models separated setosa perfectly, with the few errors between versicolor and virginica.

Getting Started
Prerequisites
Python 3.8+
Jupyter Notebook / Google Colab (Practicals 4–8 were written as notebooks)
Installation
bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
pip install scikit-learn

Only Practicals 7, 8 and 12 need an external library (scikit-learn). The rest use the Python standard library.

Running a practical
bash
# Script-based practicals (9, 10, 11, 12)
python practical-10-value-iteration/value_iteration.py

# Notebook-based practicals (4–8)
jupyter notebook practical-04-minimax-alpha-beta/practical4.ipynb
Suggested Repository Structure
.
├── README.md
├── practical-04-minimax-alpha-beta/
├── practical-05-expert-system/
├── practical-06-csp-map-coloring/
├── practical-07-bayesian-classifier/
├── practical-08-mini-ai-app/
├── practical-09-strips-planning/
├── practical-10-value-iteration/
├── practical-11-logic-inference/
├── practical-12-model-comparison/
└── reports/            # PDF lab reports
Concepts Covered

Minimax · Alpha-Beta Pruning · Expert Systems · Constraint Satisfaction · Backtracking · Naive Bayes · Text Classification · STRIPS Planning · Markov Decision Process · Value Iteration · Forward Chaining · k-NN · Decision Trees · AI Ethics & Explainability

License

This project is for academic and educational purposes
