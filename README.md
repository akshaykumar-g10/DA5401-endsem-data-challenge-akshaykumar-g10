# DA5401 – Data Challenge: Metric-Based Score Prediction

- Akshay Kumar G
- ME22B044


This project explores a learning setup where the objective is to predict how well a model-generated response matches a given evaluation criterion.  
Each example in the dataset includes a user prompt, a system instruction, a response, a metric name, and a human-assigned score.  
The goal is to estimate this score using both text and metric information.

---

## Overview

The workflow is organised into a few essential stages:

### **1. Data Preparation**
The dataset is loaded and the metric names are linked to their corresponding embedding vectors.  
The prompt, system instruction, and response text are joined into a single sequence to create a unified textual input.

### **2. Text Representation**
Each combined text entry is passed through a multilingual encoder to obtain a fixed-length numerical embedding.  
This representation captures the semantic content of the prompt–response pair and its surrounding context.

### **3. Counterfactual Negative Sampling**
The dataset is highly concentrated near the upper end of the scoring scale.  
To improve contrast between strong and weak matches, additional synthetic examples are created:

- Entries with high scores are identified.
- Their text representation is kept the same.
- The metric embedding is replaced by an unrelated metric.
- The new example is assigned a score of zero.

These counterfactual cases act as hard negatives, helping the model learn when the response does **not** fit a given metric.

### **4. Feature Construction**
To capture the relation between metric and text, four components are combined:

- Metric embedding  
- Text embedding  
- Absolute difference  
- Element-wise product  

Together, they form an interaction-oriented feature vector that supports fine-grained comparison.

### **5. Model Design**
The approach uses two parallel processing paths:  
one transforms the metric representation and the other transforms the text representation.  
Their outputs, along with the interaction features, are merged and passed through a compact prediction module.

The design remains intentionally lightweight, relying on meaningful feature interactions rather than very deep networks.

### **6. Training Procedure**
A five-fold cross-validation setup is used to ensure stability.  
In each split:

- The synthetic counterfactuals are included only in the training portion.  
- The validation set contains only original data.  
- The parameters are optimised using an adaptive method with regularisation.  
- The best checkpoint is selected based on validation RMSE.

Final predictions are obtained by averaging the outputs from all folds.  
Values are clipped to the range \([0,10]\) to match the task requirements.

---

## Results

The method delivers consistent behaviour across all folds and achieves a reliable level of accuracy on unseen data.  
Counterfactual augmentation plays an important role by reducing the natural bias toward high scores.  
The interaction-based features further enhance the model’s ability to identify subtle mismatches between the evaluation criterion and the response.

The final out-of-fold RMSE is around **2.81**, and the test predictions are well-distributed without excessive concentration at the extremes.

---

## Conclusion

This work presents a focused and practical approach to metric-aligned score prediction.  
It blends fixed metric representations with expressive text embeddings and reinforces the learning process through carefully constructed negative samples.  
Despite its simplicity, the system generalises well and handles the challenges posed by a heavily imbalanced score distribution.  
The overall design remains clear, data-efficient, and easy to adapt to related evaluation tasks.

