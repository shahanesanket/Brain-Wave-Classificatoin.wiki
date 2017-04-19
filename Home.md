Correlation: Not much correlation. 2 pairs with high correlation. Removed.

PCA: Ran PCA. Reduced to 40 features (97% variance)

Random Forest Classifier:
Accuracies - 
10 Trees = 51.5 %
100 Trees: 56.025 %

HMM: using seqlearn

complete data in single run: 37%
only one session data of one user: 41%


Neural Network:
Configuration: 75, 12, 8, 3

12 - uniform relu

8 - uniform relu
3 - normal sigmoid
loss = categorical_crossentropy
optimizer = adam
metric = accuracy
Training: epochs = 10, batch_size = 150. Total training = 1500 out of 31216
Result: accuracy = 60% on testing data. Testing accuracy on all 31216

