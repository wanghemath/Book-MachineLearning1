# MATH 7243 Interactive Machine Learning Book

**Machine Learning and Statistical Learning Theory I**  
Department of Mathematics, Northeastern University

This repository contains an interactive course book for **MATH 7243**. The goal is to help students learn machine learning as a mathematical, computational, and scientific workflow: define a prediction or discovery problem, build a model, evaluate it honestly, interpret the result, and communicate limitations.

The book is built with **Quarto**, interactive HTML pages, and independent-study Python labs. The labs are designed to open directly in **Google Colab** so students can study and experiment without local setup.

## Repository

Course book repository:

```text
https://github.com/wanghemath/Book-MachineLearning1
```

## Main components

The project is organized around four connected resources:

1. **Quarto book chapters** in `chapters/`
2. **Interactive HTML demonstrations** linked from the book
3. **Python computer labs** in `labs/`
4. **Project and reference materials** for final-project development

Students should read the chapter, explore the interactive HTML page, and then complete the corresponding Python lab.

## Learning philosophy

This book emphasizes:

- mathematical foundations before software;
- visual and interactive explanations;
- reproducible Python workflows;
- leakage-safe model evaluation;
- baselines before advanced models;
- error analysis and model interpretation;
- responsible use of AI tools;
- final-project communication.

The Python labs are written for **independent study**. Each lab includes background, code, interpretation, exercises, and an exit ticket.

## Chapter and lab map

| Chapter | Topic | Book chapter | Colab lab |
|---:|---|---|---|
| 01 | What Is Machine Learning? | `chapters/chapter-01-*.qmd` | [`chapter-01-first-ml-workflow.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-01-first-ml-workflow.ipynb) |
| 02 | Data, Features, Labels, and Prediction Problems | `chapters/chapter-02-*.qmd` | [`chapter-02-data-preparation.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-02-data-preparation.ipynb) |
| 03 | Mathematical Toolkit for Machine Learning | `chapters/chapter-03-*.qmd` | [`chapter-03-math-review.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-03-math-review.ipynb) |
| 04 | Linear Regression: First Supervised Model | `chapters/chapter-04-*.qmd` | [`chapter-04-linear-regression-scratch.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-04-linear-regression-scratch.ipynb) |
| 05 | Least Squares, Matrix Calculus, and Geometry | `chapters/chapter-05-*.qmd` | [`chapter-05-least-squares-geometry.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-05-least-squares-geometry.ipynb) |
| 06 | Linear Regression Assumptions and Diagnostics | `chapters/chapter-06-*.qmd` | [`chapter-06-regression-diagnostics.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-06-regression-diagnostics.ipynb) |
| 07 | Regularized Linear Regression | `chapters/chapter-07-*.qmd` | [`chapter-07-regularized-regression.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-07-regularized-regression.ipynb) |
| 08 | Logistic Regression and Linear Classification | `chapters/chapter-08-*.qmd` | [`chapter-08-logistic-regression-scratch.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-08-logistic-regression-scratch.ipynb) |
| 09 | Softmax Regression and Multiclass Linear Classifiers | `chapters/chapter-09-*.qmd` | [`chapter-09-softmax-regression.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-09-softmax-regression.ipynb) |
| 10 | Generative Linear Classifiers: GDA, LDA, and QDA | `chapters/chapter-10-*.qmd` | [`chapter-10-gda-lda-qda.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-10-gda-lda-qda.ipynb) |
| 11 | Classification Metrics and Model Evaluation | `chapters/chapter-11-*.qmd` | [`chapter-11-classification-metrics-evaluation.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-11-classification-metrics-evaluation.ipynb) |
| 12 | Gradient Descent, SGD, and Newton's Method | `chapters/chapter-12-*.qmd` | [`chapter-12-gradient-descent-sgd-newton.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-12-gradient-descent-sgd-newton.ipynb) |
| 13 | Resampling, Cross-Validation, and Bias-Variance | `chapters/chapter-13-*.qmd` | [`chapter-13-resampling-cross-validation-bias-variance.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-13-resampling-cross-validation-bias-variance.ipynb) |
| 14 | Perceptron and Artificial Neural Networks | `chapters/chapter-14-*.qmd` | [`chapter-14-perceptron-artificial-neural-networks.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-14-perceptron-artificial-neural-networks.ipynb) |
| 15 | Backpropagation and Automatic Differentiation | `chapters/chapter-15-*.qmd` | [`chapter-15-backpropagation-automatic-differentiation.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-15-backpropagation-automatic-differentiation.ipynb) |
| 16 | Convolutional Neural Networks | `chapters/chapter-16-*.qmd` | [`chapter-16-convolutional-neural-networks-tensorflow.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-16-convolutional-neural-networks-tensorflow.ipynb) |
| 17 | CNN Project Starter and Transfer Learning | `chapters/chapter-17-*.qmd` | [`chapter-17-cnn-project-starter-transfer-learning-tensorflow.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-17-cnn-project-starter-transfer-learning-tensorflow.ipynb) |
| 18 | Recurrent Neural Networks, LSTM, GRU, and Sequence Models | `chapters/chapter-18-*.qmd` | [`chapter-18-rnn-lstm-gru-sequence-models-tensorflow.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-18-rnn-lstm-gru-sequence-models-tensorflow.ipynb) |
| 19 | Transformers, Attention, Foundation Models, and AI-Assisted ML | `chapters/chapter-19-*.qmd` | [`chapter-19-transformers-attention-foundation-models-ai-assisted-ml-tensorflow.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-19-transformers-attention-foundation-models-ai-assisted-ml-tensorflow.ipynb) |
| 20 | Naive Bayes and Text Classification | `chapters/chapter-20-*.qmd` | [`chapter-20-naive-bayes-text-classification.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-20-naive-bayes-text-classification.ipynb) |
| 21 | k-Nearest Neighbors | `chapters/chapter-21-*.qmd` | [`chapter-21-k-nearest-neighbors.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-21-k-nearest-neighbors.ipynb) |
| 22 | Tree Methods, Random Forests, and Boosting | `chapters/chapter-22-*.qmd` | [`chapter-22-tree-methods-random-forests-boosting.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-22-tree-methods-random-forests-boosting.ipynb) |
| 23 | Support Vector Machines and Kernel Methods | `chapters/chapter-23-*.qmd` | [`chapter-23-support-vector-machines-kernel-methods.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-23-support-vector-machines-kernel-methods.ipynb) |
| 24 | PCA and Dimension Reduction | `chapters/chapter-24-*.qmd` | [`chapter-24-pca-dimension-reduction.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-24-pca-dimension-reduction.ipynb) |
| 25 | Clustering | `chapters/chapter-25-*.qmd` | [`chapter-25-clustering.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-25-clustering.ipynb) |
| 26 | Gaussian Mixture Models and the EM Algorithm | `chapters/chapter-26-*.qmd` | [`chapter-26-gaussian-mixture-models-em.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-26-gaussian-mixture-models-em.ipynb) |
| 27 | Spectral Clustering and Graph-Based Learning | `chapters/chapter-27-*.qmd` | [`chapter-27-spectral-clustering-graph-based-learning.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-27-spectral-clustering-graph-based-learning.ipynb) |
| 28 | PAC Learning, VC Dimension, No Free Lunch, and Final Project Communication | `chapters/chapter-28-*.qmd` | [`chapter-28-pac-vc-no-free-lunch-final-project-communication.ipynb`](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-28-pac-vc-no-free-lunch-final-project-communication.ipynb) |

## Python labs

All labs are stored in the `labs/` folder.

- Chapter 01: [What Is Machine Learning?](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-01-first-ml-workflow.ipynb) (`labs/chapter-01-first-ml-workflow.ipynb`)
- Chapter 02: [Data, Features, Labels, and Prediction Problems](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-02-data-preparation.ipynb) (`labs/chapter-02-data-preparation.ipynb`)
- Chapter 03: [Mathematical Toolkit for Machine Learning](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-03-math-review.ipynb) (`labs/chapter-03-math-review.ipynb`)
- Chapter 04: [Linear Regression: First Supervised Model](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-04-linear-regression-scratch.ipynb) (`labs/chapter-04-linear-regression-scratch.ipynb`)
- Chapter 05: [Least Squares, Matrix Calculus, and Geometry](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-05-least-squares-geometry.ipynb) (`labs/chapter-05-least-squares-geometry.ipynb`)
- Chapter 06: [Linear Regression Assumptions and Diagnostics](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-06-regression-diagnostics.ipynb) (`labs/chapter-06-regression-diagnostics.ipynb`)
- Chapter 07: [Regularized Linear Regression](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-07-regularized-regression.ipynb) (`labs/chapter-07-regularized-regression.ipynb`)
- Chapter 08: [Logistic Regression and Linear Classification](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-08-logistic-regression-scratch.ipynb) (`labs/chapter-08-logistic-regression-scratch.ipynb`)
- Chapter 09: [Softmax Regression and Multiclass Linear Classifiers](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-09-softmax-regression.ipynb) (`labs/chapter-09-softmax-regression.ipynb`)
- Chapter 10: [Generative Linear Classifiers: GDA, LDA, and QDA](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-10-gda-lda-qda.ipynb) (`labs/chapter-10-gda-lda-qda.ipynb`)
- Chapter 11: [Classification Metrics and Model Evaluation](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-11-classification-metrics-evaluation.ipynb) (`labs/chapter-11-classification-metrics-evaluation.ipynb`)
- Chapter 12: [Gradient Descent, SGD, and Newton's Method](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-12-gradient-descent-sgd-newton.ipynb) (`labs/chapter-12-gradient-descent-sgd-newton.ipynb`)
- Chapter 13: [Resampling, Cross-Validation, and Bias-Variance](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-13-resampling-cross-validation-bias-variance.ipynb) (`labs/chapter-13-resampling-cross-validation-bias-variance.ipynb`)
- Chapter 14: [Perceptron and Artificial Neural Networks](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-14-perceptron-artificial-neural-networks.ipynb) (`labs/chapter-14-perceptron-artificial-neural-networks.ipynb`)
- Chapter 15: [Backpropagation and Automatic Differentiation](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-15-backpropagation-automatic-differentiation.ipynb) (`labs/chapter-15-backpropagation-automatic-differentiation.ipynb`)
- Chapter 16: [Convolutional Neural Networks](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-16-convolutional-neural-networks-tensorflow.ipynb) (`labs/chapter-16-convolutional-neural-networks-tensorflow.ipynb`)
- Chapter 17: [CNN Project Starter and Transfer Learning](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-17-cnn-project-starter-transfer-learning-tensorflow.ipynb) (`labs/chapter-17-cnn-project-starter-transfer-learning-tensorflow.ipynb`)
- Chapter 18: [Recurrent Neural Networks, LSTM, GRU, and Sequence Models](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-18-rnn-lstm-gru-sequence-models-tensorflow.ipynb) (`labs/chapter-18-rnn-lstm-gru-sequence-models-tensorflow.ipynb`)
- Chapter 19: [Transformers, Attention, Foundation Models, and AI-Assisted ML](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-19-transformers-attention-foundation-models-ai-assisted-ml-tensorflow.ipynb) (`labs/chapter-19-transformers-attention-foundation-models-ai-assisted-ml-tensorflow.ipynb`)
- Chapter 20: [Naive Bayes and Text Classification](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-20-naive-bayes-text-classification.ipynb) (`labs/chapter-20-naive-bayes-text-classification.ipynb`)
- Chapter 21: [k-Nearest Neighbors](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-21-k-nearest-neighbors.ipynb) (`labs/chapter-21-k-nearest-neighbors.ipynb`)
- Chapter 22: [Tree Methods, Random Forests, and Boosting](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-22-tree-methods-random-forests-boosting.ipynb) (`labs/chapter-22-tree-methods-random-forests-boosting.ipynb`)
- Chapter 23: [Support Vector Machines and Kernel Methods](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-23-support-vector-machines-kernel-methods.ipynb) (`labs/chapter-23-support-vector-machines-kernel-methods.ipynb`)
- Chapter 24: [PCA and Dimension Reduction](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-24-pca-dimension-reduction.ipynb) (`labs/chapter-24-pca-dimension-reduction.ipynb`)
- Chapter 25: [Clustering](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-25-clustering.ipynb) (`labs/chapter-25-clustering.ipynb`)
- Chapter 26: [Gaussian Mixture Models and the EM Algorithm](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-26-gaussian-mixture-models-em.ipynb) (`labs/chapter-26-gaussian-mixture-models-em.ipynb`)
- Chapter 27: [Spectral Clustering and Graph-Based Learning](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-27-spectral-clustering-graph-based-learning.ipynb) (`labs/chapter-27-spectral-clustering-graph-based-learning.ipynb`)
- Chapter 28: [PAC Learning, VC Dimension, No Free Lunch, and Final Project Communication](https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-28-pac-vc-no-free-lunch-final-project-communication.ipynb) (`labs/chapter-28-pac-vc-no-free-lunch-final-project-communication.ipynb`)

## Opening labs in Google Colab

To open a lab in Colab, use the links in the table above or replace the file name in this pattern:

```text
https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/<lab-file-name>.ipynb
```

For example:

```text
https://colab.research.google.com/github/wanghemath/Book-MachineLearning1/blob/main/labs/chapter-01-first-ml-workflow.ipynb
```

## Local setup

Students who prefer local work can use Python 3.10 or later.

A minimal setup is:

```bash
python -m venv .venv
source .venv/bin/activate
pip install numpy pandas matplotlib scikit-learn scipy jupyter
```

Some deep-learning labs use TensorFlow:

```bash
pip install tensorflow
```

Then start Jupyter:

```bash
jupyter lab
```

## Rendering the Quarto book

Install Quarto from the official Quarto website, then render the book locally:

```bash
quarto render
```

To preview while editing:

```bash
quarto preview
```

Typical Quarto files include:

- `_quarto.yml`
- `index.qmd`
- `introduction.qmd`
- `labs-summary.qmd`
- `interactive-htmls-summary.qmd`
- `project-guide.qmd`
- `references.qmd`
- `references.bib`

## Suggested student workflow

For each chapter:

1. Read the Quarto chapter.
2. Use the interactive HTML demonstration.
3. Open the corresponding Python lab in Colab.
4. Run every code cell.
5. Modify at least one experiment.
6. Answer the exit-ticket questions.
7. Save notes about what worked, what failed, and what you still need to understand.

For final projects:

1. Start with a clear question.
2. Define the data matrix, target, and evaluation metric.
3. Build a simple baseline.
4. Compare stronger models.
5. Use validation data for model selection.
6. Use the test set only once for final evaluation.
7. Include error analysis and limitations.
8. Document all AI assistance.

## Responsible AI use

Students may use AI tools to:

- clarify concepts;
- debug code;
- generate study questions;
- check mathematical derivations;
- improve explanations;
- plan experiments.

Students should not use AI tools to bypass understanding. AI-generated work must be verified and acknowledged when used in assignments or projects.

A good AI-assisted study habit is:

1. ask for an explanation;
2. test the claim in code;
3. compare with the course notes;
4. rewrite the idea in your own words;
5. record what was verified.

## File and naming conventions

Recommended structure:

```text
.
├── _quarto.yml
├── index.qmd
├── introduction.qmd
├── labs-summary.qmd
├── interactive-htmls-summary.qmd
├── project-guide.qmd
├── references.qmd
├── references.bib
├── chapters/
├── labs/
├── html/
├── assets/
└── README.md
```

Notebook names use lowercase words separated by hyphens, for example:

```text
chapter-24-pca-dimension-reduction.ipynb
```

## Instructor notes

This project is intended for a graduate machine-learning course with students from mathematics, statistics, applied mathematics, data science, and related fields. The course balances theory, computation, and applied modeling.

The book can also support modular teaching:

- early chapters for supervised learning foundations;
- middle chapters for neural networks and optimization;
- later chapters for classical ML, unsupervised learning, and learning theory;
- final project materials for independent research-style modeling.

## License and attribution

Add the desired license for the repository before public release. If external datasets, images, or references are added, include proper attribution and licensing information.

## Status

Current version includes:

- 28 Quarto book chapters;
- interactive HTML resources;
- 28 independent-study Python labs;
- TensorFlow labs for deep-learning and sequence-model chapters;
- project guide and references.

