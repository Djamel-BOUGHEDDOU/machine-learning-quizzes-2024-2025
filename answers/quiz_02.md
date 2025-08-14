# 📋 Machine Learning & Analytics Quiz 02

Formatted for easy Google Forms import.  
Each question has four options (A–D), with the correct answer marked (✅) when known.

---

### 1. How does the kernel trick enable SVMs to handle non-linear classification problems?
A. By explicitly computing all possible feature combinations in a high-dimensional space  
B. By projecting data into a finite-dimensional space using matrix factorization  
C. By allowing inner product computations in an implicitly defined (possibly infinite-dimensional) feature space without ever computing the mapping explicitly ✅  
D. By using decision trees to approximate non-linear boundaries  

---

### 2. In a fraud detection system where identifying fraudulent transactions is more critical, which metric is generally prioritized?
A. Accuracy  
B. Precision  
C. F1-score  
D. Recall ✅  

---

### 3. Which sampling strategy in active learning focuses on capturing underrepresented or unknown items?
A. Uncertainty sampling  
B. Random sampling  
C. Ensemble sampling  
D. Diversity sampling ✅  

---

### 4. Which of the following best describes the role of support vectors in an SVM?
A. They are the samples used for cross-validation  
B. They define the decision boundary of the classifier ✅  
C. They are the incorrectly classified training samples  
D. They help optimize the kernel function  

---

### 5. The “C” parameter in SVM controls:
A. The margin of the decision boundary ✅  
B. The number of features used  
C. The depth of the tree  
D. The number of support vectors  

---

### 6. What is the purpose of the cross-entropy loss function?
A. To measure the Euclidean distance between predictions and targets  
B. To ensure all weights remain small  
C. To guarantee convexity of the optimization problem  
D. To measure the difference between predicted and target probability distributions ✅  

---

### 7. What does a lift value of 2.0 in the top decile of a marketing campaign model's prediction scores indicate?
A. The top decile is twice as likely to contain positive responses compared to a random selection ✅  
B. The model is 2.0% accurate in the top decile  
C. The model has a 2.0% chance of being correct  
D. The top decile has half the positive responses compared to a random selection  

---

### 8. What is the purpose of hyper-parameter tuning?
A. To reduce overfitting on training data  
B. To improve generalization by optimizing model configuration ✅  
C. To increase training speed  
D. To perform feature selection  

---

### 9. What is transfer learning?
A. Moving a trained model between different hardware  
B. Using knowledge from one task to improve performance on another ✅  
C. Converting models between different frameworks  
D. Training separate models for different parts of a task  

---

### 10. What is the main purpose of dropout in neural networks?
A. Speed up training  
B. Reduce memory requirements  
C. Prevent overfitting ✅  
D. Fix vanishing gradients  

---

### 11. In active learning, "uncertainty sampling" focuses on selecting:
A. Random data points from the dataset  
B. Data points near the decision boundary where the model is uncertain ✅  
C. Only data points with high prediction confidence  
D. Data that has already been labeled  

---

### 12. Which method is commonly used to measure interactions between input features in a neural network?
A. Computing partial derivatives of the output with respect to each feature independently  
B. Randomly masking features one at a time and observing output changes  
C. Applying dropout to the network during training  
D. Calculating second-order partial derivatives (Hessian) with respect to pairs of input features ✅  

---

### 13. What is the primary goal of active learning?
A. To maximize model performance with minimal labeled data ✅  
B. To replace human annotators completely with automated systems  
C. To create the most complex models possible  
D. To generate synthetic training data  

---

### 14. You are applying GridSearchCV to an SVM model. You specify kernel='rbf', C=[0.1, 1, 10], and gamma=[0.01, 0.1, 1]. How many models will be trained in total?
A. 3 models  
B. 6 models  
C. 9 models ✅  
D. 27 models  

---

### 15. Why are Support Vector Machines (SVMs) particularly well-suited for use in active learning frameworks?
A. Because they can generate synthetic data to expand the training set  
B. Because their decision boundary allows selection of the most informative samples, typically those closest to the margin ✅  
C. Because they require a very large number of labeled examples to perform well  
D. Because they automatically assign labels to unlabeled data with high accuracy  

---

### 16. Compared to Grid Search, Random Search:
A. Explores fewer combinations but is often more efficient ✅  
B. Always finds the best hyperparameters  
C. Is more accurate but slower  
D. Only works with tree-based models  

---

### 17. Which weight initialization technique is specifically designed for layers with ReLU activation?
A. He initialization ✅  
B. Xavier/Glorot initialization  
C. Random normal initialization  
D. Zero initialization  

---

### 18. How do NLP pre-training methods mitigate the challenges of manual annotation?
A. By relying on large-scale unsupervised learning tasks that use raw text without human labels ✅  
B. By requiring humans to label every sentence in massive corpora before training  
C. By ignoring data quality and including all collected text regardless of noise  
D. By using fully supervised learning from the start without any pre-training  

---

### 19. Which of the following statements is TRUE regarding gradient computation in neural networks?
A. The perturbation method requires one forward and one backward pass regardless of the number of weights  
B. Backpropagation requires one forward pass plus one backward pass, independent of the number of weights ✅  
C. The perturbation method requires fewer computations than backpropagation for large networks  
D. Backpropagation estimates gradients by perturbing each weight individually  

---

### 20. Which of the following accurately describes the vanishing gradient problem?
A. Gradients becoming extremely large during backpropagation  
B. Gradients becoming extremely small as they propagate to earlier layers ✅  
C. Gradients oscillating between large positive and negative values  
D. Gradients becoming exactly zero after a certain number of epochs  

---

### 21. Why does the Sequential Minimal Optimization (SMO) algorithm update exactly two Lagrange multipliers at each iteration?
A. Because updating a single Lagrange multiplier violates the equality constraint of the optimization problem ✅  
B. Because only two data points are needed to define the SVM margin  
C. Because more than two updates would require kernel approximation  
D. Because the algorithm performs a binary classification on two samples at a time  

---

### 22. Using the perturbation method, the derivative of loss L with respect to weight wᵢ is approximated as: ∂Loss/∂wᵢ ≈ [Loss(wᵢ + ε) − Loss(wᵢ)] / ε. If the network has W weights, how many forward passes are needed to compute all gradients?
A. 1 forward pass  
B. W forward passes  
C. W+1 forward passes ✅  
D. 2W forward passes  

---

### 23. When should you NOT use active learning?
A. When dealing with small datasets  
B. When annotation costs are extremely high  
C. When regulations require full annotation of all data ✅  
D. When you need to capture rare or edge cases  

---

### 24. You have two models, Model A and Model B. Model A has a higher AUC but lower precision in the top 10% of predicted probabilities. Model B has a lower AUC but higher precision in the top 10%. Which model would you choose if you want to target the most likely positive cases with limited resources?
A. Either model, as AUC is the most important metric  
B. Neither model, as AUC should always be 1.0  
C. Model A  
D. Model B ✅  

---

### 25. What does an AUC of 0.75 signify for a binary classification model?
A. The model correctly classifies 75% of all instances  
B. The model has a 75% chance of perfect prediction  
C. The model has a 75% probability of ranking a randomly chosen positive instance higher than a randomly chosen negative instance ✅  
D. The model's precision is 75%  

---

### 26. What is the main reason for solving the dual form of the SVM optimization problem instead of the primal?
A. The dual form always converges faster than the primal  
B. The dual allows the use of kernel functions to handle non-linear decision boundaries ✅  
C. The primal form cannot handle high-dimensional data  
D. The dual form has fewer variables than the primal  

---

### 27. How can backpropagation be used to analyze the sensitivity of the network output to an input feature xⱼ?
A. By numerically estimating the change in output through small input perturbations and one forward pass only  
B. By randomly setting xⱼ to zero and checking output difference  
C. By retraining the network after removing xⱼ  
D. By computing the partial derivative of the output with respect to xⱼ using backpropagation ✅  

---

### 28. If a binary classification model has an ROC curve that lies close to the diagonal line (y = x), what does this indicate about the model's performance?
A. The model is performing perfectly  
B. The model is performing no better than random guessing ✅  
C. The model has high precision and recall  
D. The model is overfitting the data  

---

### 29. Which training approach allows NLP models to learn useful language representations without any human-labeled data?
A. Supervised learning with large annotated datasets  
B. Training only on manually labeled sentiment analysis datasets  
C. Reinforcement learning with explicit rewards from human feedback only  
D. Unsupervised or self-supervised learning using proxy tasks like masked language modeling ✅  

---

### 30. Why is it bad practice to tune hyper-parameters using the test set?
A. It makes the model train faster  
B. It leads to overfitting on validation data  
C. It inflates performance estimates and biases model evaluation ✅  
D. It prevents convergence of the model  

---
