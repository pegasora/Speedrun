# AI Data Analysis

Lectures and assignments from a university course on data analysis and machine learning. You'll go from loading and cleaning data, to classical models (regression, trees, clustering, SVMs), to neural networks with Keras.

## Folder layout

```
AI-Data-Analysis/
├── Lectures/      Lecture slides and notes, numbered in order
└── Assignments/   Hands-on programming assignments
```

## Setup

```bash
uv add numpy pandas matplotlib scikit-learn keras tensorflow
```

## Lectures

Each lecture has its own folder with the slides plus any in-class code, notebooks, and datasets that go with it. The slides are PowerPoint files. GitHub can't preview them, so clicking a slide link downloads the deck.

| # | Topic | Slides | Notes |
|:---:|---|---|---|
| 03 | [Overview of AI Models](Lectures/lecture3_overview_of_ai_models/) | [PPTX](Lectures/lecture3_overview_of_ai_models/Lecture%203%20-%20Overview%20of%20AI%20Models.pptx) |  |
| 04 | [Data Manipulation](Lectures/lecture4_data_manipulation/) | [PPTX](Lectures/lecture4_data_manipulation/Lecture%204%20-%20Data%20Manipulation.pptx) |  |
| 05 | [Regression Models](Lectures/lecture5_regression_models/) | [PPTX](Lectures/lecture5_regression_models/Lecture%205%20-%20Regression%20Models.pptx) |  |
| 06 | [Bayesian Models](Lectures/lecture6_Bayesian_Models/) | [PPTX](Lectures/lecture6_Bayesian_Models/Lecture%206%20-%20Bayesian%20Models.pptx) |  |
| 07 | [Decision Trees](Lectures/lecture7_decision_trees/) | [PPTX](Lectures/lecture7_decision_trees/Lecture%207%20-%20Decision%20Trees.pptx) | [Decision tree diagram](Lectures/lecture7_decision_trees/decision_tree.pdf) |
| 08 | [Boosting and Bagging](Lectures/lecture8_boosting_and_bagging/) | — | [Boosting and bagging notes](Lectures/lecture8_boosting_and_bagging/boosting_and_bagging.md) |
| 09 | [Classification Problems](Lectures/lecture9_classification_problems/) | [PPTX](Lectures/lecture9_classification_problems/Lecture%209%20-%20Classification%20Problems.pptx) |  |
| 10 | [Clustering Algorithms](Lectures/lecture10_clustering_algrorithms/) | [PPTX](Lectures/lecture10_clustering_algrorithms/Lecture%2010%20-%20Clustering%20Algorithms.pptx) |  |
| 11 | [The Hardy Boys Problem](Lectures/lecture11_hardy_boys/) | [PPTX](Lectures/lecture11_hardy_boys/Lecture%2011%20-%20The%20Hardy%20Boys%20Problem.pptx) |  |
| 12 | [Tabular Data Exploration](Lectures/lecture12_tabular_exploration/) | [PPTX](Lectures/lecture12_tabular_exploration/Lecture%2012%20-%20Assignment%203%20Tabular%20Data%20Exploration.pptx) |  |
| 13 | [Support Vector Machines](Lectures/lecture13_SVMS/) | [PPTX](Lectures/lecture13_SVMS/Lecture%2013%20-%20Support%20Vector%20Machines.pptx) |  |
| 14 | [Gradient Descent](Lectures/lecture14_gradient_descent/) | [PPTX](Lectures/lecture14_gradient_descent/Lecture%2014%20-%20Gradient%20Descent.pptx) |  |
| 15 | [Neural Networks](Lectures/lecture15_neural_networks/) | [PPTX](Lectures/lecture15_neural_networks/Lecture%2015%20-%20Neural%20Networks.pptx) |  |
| 16 | [Backpropagation](Lectures/lecture16_backpropagation/) | [PPTX](Lectures/lecture16_backpropagation/Lecture%2016%20-%20Backpropagation.pptx) | [Backpropagation notes](Lectures/lecture16_backpropagation/Backpropagation%20Notes.pdf) |
| 17 | [Neural Network Hyperparameters](Lectures/lecture17_neural_network_hyperparameters/) | [PPTX](Lectures/lecture17_neural_network_hyperparameters/Lecture%2017%20-%20Neural%20Network%20Hyperparameters.pptx) | [Update rule and regularization notes](Lectures/lecture17_neural_network_hyperparameters/Update%20Rule%20and%20Regularization%20Notes.pdf) |
| 18 | [Training a Model in Keras](Lectures/lecture18_training_model_in_keras/) | [PPTX](Lectures/lecture18_training_model_in_keras/Lecture%2018%20-%20Training%20a%20Model%20in%20Keras.pptx) |  |
| 19 | [Convolutional Neural Networks](Lectures/lecture19_convolutional_neural_networks/) | [PPTX](Lectures/lecture19_convolutional_neural_networks/Lecture%2019%20-%20Convolutional%20Neural%20Networks.pptx) |  |

### Suggested grouping

| Block | Lectures | Focus |
|---|:---:|---|
| Working with data | 03–04 | Model overview, pandas, cleaning data |
| Classical models | 05–13 | Regression, Bayes, trees, ensembles, clustering, SVMs |
| Neural networks | 14–19 | Gradient descent, backpropagation, Keras, CNNs |

> If you're mainly here for vision, **lectures 14–19** are the most relevant. CNNs (lecture 19) are the foundation of most modern vision models.

## Assignments

See [Assignments/](Assignments/) for the list of assignments and which lectures they go with.

Back to [AI-Related](../).
