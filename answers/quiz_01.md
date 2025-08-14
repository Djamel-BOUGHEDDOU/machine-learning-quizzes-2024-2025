# 📋 Machine Learning & Analytics Quiz 10

This quiz is formatted for easy import into Google Forms.  
Each question has four options (A–D), with the correct answer marked when known.

---

### 1. What does it mean that machine learning is an "ill-posed" problem?
A. Machine learning problems are poorly formulated  
B. Machine learning algorithms are too complex  
C. There is more than one model that can be consistent with the training data ✅  
D. Machine learning models cannot be proven mathematically  

---

### 2. What is the primary difference between descriptive analytics and predictive analytics?
A. Descriptive analytics focuses on what happened, while predictive analytics forecasts future outcomes ✅  
B. Predictive analytics is only used in artificial intelligence  
C. Descriptive analytics requires machine learning models, while predictive analytics does not  
D. There is no difference; both terms are interchangeable  

---

### 3. What is under-fitting in the context of machine learning?
A. When a model is too complex and captures noise in the training data  
B. When a model is too simple to capture the fundamental patterns in the data ✅  
C. When a model fails only on specific data points  
D. When a model uses too many features  

---

### 4. In boosting, how are weak learners trained?
A. Independently and in parallel  
B. Sequentially, focusing on misclassified instances ✅  
C. Using random subsets of features  
D. By using a single weak learner repeatedly  

---

### 5. Which method combines weak classifiers into a strong classifier by majority voting?
A. Boosting  
B. Bagging ✅  
C. Stacking  
D. All of the above  

---

### 6. In the context of decision trees, what does Shannon's entropy measure?
A. The computational complexity of the algorithm  
B. The impurity or uncertainty in a set of examples ✅  
C. The number of features in the dataset  
D. The maximum depth of the resulting tree  

---

### 7. What type of splits does CART exclusively use?
A. Multi-way splits  
B. Binary splits ✅  
C. Ternary splits  
D. It adapts based on the feature type  

---

### 8. In a voting ensemble for classification, what is "hard voting"?
A. Using the arithmetic mean of model outputs  
B. Using class probabilities to determine the final prediction  
C. Taking the most frequent class prediction across all models ✅  
D. Weighting models based on their accuracy  

---

### 9. Which ensemble method uses bootstrap sampling to create diverse training sets for individual models?
A. Voting  
B. Stacking  
C. Bagging ✅  
D. Boosting  

---

### 10. Lazy learners typically have slow training times but fast prediction times.
A. True  
B. False ✅  

---

### 11. What is the primary purpose of a KD-Tree in similarity-based learning?
A. To reduce the dimensionality of the data  
B. To partition the feature space for efficient nearest neighbor searches ✅  
C. To normalize features for distance calculations  
D. To assign weights to training instances  

---

### 12. The construction of a KD-Tree involves recursively splitting the dataset based on:
A. Feature importance scores  
B. Cluster centroids  
C. The median value of a selected feature axis ✅  
D. Entropy reduction  

---

### 13. In a KD-Tree, where are the data points stored?
A. Only in leaf nodes ✅  
B. In internal nodes only  
C. In both internal and leaf nodes  
D. In a separate hash table  

---

### 14. During the pruning step of a KD-Tree nearest neighbor search (k = 3), which distance is compared to the query point’s distance from the splitting hyperplane?
A. Distance to the nearest neighbor in the candidate list  
B. Distance to the farthest neighbor in the candidate list ✅  
C. Distance to the median neighbor  
D. Average distance of all neighbors  

---

### 15. When pruning a subtree in a KD-Tree during a k = 3 search, the subtree is ignored if:
A. The hyperplane distance is smaller than the nearest neighbor’s distance  
B. The hyperplane distance is zero  
C. The hyperplane distance matches the query point’s coordinates  
D. The hyperplane distance is larger than the farthest neighbor’s distance ✅  

---

### 16. What is the main assumption of the Naïve Bayes classifier?
A. All features are conditionally independent given the class label ✅  
B. All features depend on the target variable  
C. Only numerical features are considered  
D. It assumes a linear relationship between features  

---

### 17. Laplace smoothing (additive smoothing) is used in Naïve Bayes to handle:
A. Overfitting  
B. Missing values in the dataset  
C. Zero probability problems ✅  
D. Feature scaling  

---

### 18. What is the main advantage of Bayesian Networks over Naïve Bayes?
A. Bayesian Networks can model complex dependencies between variables ✅  
B. Bayesian Networks do not require training data  
C. Bayesian Networks are always computationally faster  
D. Bayesian Networks assume all variables are independent  

---

### 19. Laplace smoothing is applied to:
A. Categorical features  
B. Binary features  
C. Continuous features  
D. All of the above ✅  

---

### 20. A dataset contains Age (continuous) and Education Level (categorical). How can we adapt Naive Bayes?
A. Use Gaussian Naive Bayes for Age and Categorical Naive Bayes for Education Level, then combine their likelihoods ✅  
B. Convert Age into categorical bins and apply Categorical Naive Bayes to both features  
C. Ignore Education Level and use only Gaussian Naive Bayes on Age  
D. Use a decision tree instead, as Naive Bayes cannot handle mixed data  

---

### 21. In a Bayesian network with the structure A → B ← C, which statement describes the independence of A and C?
A. A and C are always independent  
B. A and C are independent if B is unobserved, but dependent if B is observed ✅  
C. A and C are dependent if B is unobserved, but independent if B is observed  
D. A and C are always dependent  

---

### 22. Naïve Bayes email spam example: both "free" and "money" present. How is likelihood estimated?
A. Multiply the probabilities of "free" in spam, "money" in spam, and the prior probability of spam ✅  
B. Multiply the probabilities of "free" in spam and "money" in spam, then divide by the prior probability of spam  
C. Add the probabilities of "free" in spam and "money" in spam, then multiply by the prior probability of spam  
D. Use only the higher probability of the two features and ignore the prior  

---

### 23. In a Bayesian network, what does the Markov blanket of a node include?
A. Only its parent nodes  
B. Its parents, children, and siblings  
C. All nodes in the network connected by paths  
D. Its parents, children, and the parents of its children ✅  

---

### 24. What happens when the learning rate in gradient descent is high while minimizing loss?
A. It always reaches the minima quickly  
B. It overshoots the maxima  
C. Most of the times, it overshoots the minima ✅  
D. Nothing happens  

---

### 25. What is the output of gradient descent after each iteration?
A. Updated w0, w1 ✅  
B. error value J(w0, w1)  
C. error value J(w1, w0)  
D. A better learning rate  

---

### 26. Minimum number of parameters optimized by gradient descent in multivariate linear regression?
A. 1  
B. 2  
C. 3 ✅  
D. 4  

---

### 27. Gradient descent tries to:
A. Maximize the learning rate  
B. Maximize the cost function  
C. Minimize the learning rate  
D. Minimize the cost function ✅  

---

### 28. The value of a Sigmoid function is the threshold value for classification decision.
A. True  
B. False ✅  

---

### 29. Logistic regression, threshold = 0.5. Logistic(w·d) = 0.7. What is y?
A. 0  
B. 0.3  
C. 0.7  
D. 1 ✅  

---

### 30. Advantage of Binary Cross-Entropy Loss in logistic regression?
A. Less sensitive to outliers  
B. Produces gradients that promote faster and more stable training ✅  
C. Easier to visualize and interpret than Squared Error Loss  
D. More suitable for multi-class classification problems  

---
