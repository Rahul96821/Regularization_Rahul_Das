# ⚽ Neural Network Regularization – Football Header Prediction

This project explores **regularization techniques in deep learning** using a football-inspired dataset.
You are hired as an AI expert by the **French Football Corporation** to help determine where the goalkeeper should kick the ball so that French players are more likely to hit it with their head.

The project compares:

* A **baseline 3-layer neural network**
* A model with **L2 regularization**
* A model with **Dropout regularization**

---

## 🚀 Features

* Implementation of forward & backward propagation from scratch
* Support for **L2 regularization**
* Support for **Dropout regularization**
* Decision boundary visualization
* Training and test accuracy evaluation

---

## 📂 Project Structure

```
├── reg_utils.py               # Utility functions (activation, cost, prediction, etc.)
├── testCases.py                # Provided test cases
├── public_tests.py             # Additional validation tests
├── regularization_notebook.py  # Main training script (model definition + experiments)
├── README.md                   # Project documentation
```

---

## 📊 Results

| Model                               | Train Accuracy | Test Accuracy |
| ----------------------------------- | -------------- | ------------- |
| 3-layer NN (No regularization)      | **95%**        | 91.5%         |
| 3-layer NN + L2 Regularization      | 94%            | **93%**       |
| 3-layer NN + Dropout Regularization | 93%            | **95%**       |

* **Observation:** Regularization slightly reduces training performance but improves generalization on test data.
* **L2 regularization** smooths the decision boundary.
* **Dropout** prevents overfitting by randomly shutting down neurons.
