# DakshJain_ML_Challenge

Data Analysis Key Findings
Hardware Utilization: The script successfully utilized cuda (GPU) for faster computations, as indicated by the device setup.
Dataset Overview: The Caltech-256 dataset contained a total of 30607 samples, which were split into:
Training set: 24485 samples
Validation set: 3060 samples
Test set: 3062 samples
The dataset comprises 257 distinct classes.
Model Architecture: An AdvancedCaltechModel was employed, leveraging a ResNet50 backbone initialized with IMAGENET1K_V1 pre-trained weights and a custom classification head incorporating a Dropout(0.4) layer for regularization.

Training Performance (8 Epochs):
Training accuracy increased from 58.11% in Epoch 1 to 97.74% in Epoch 8.
Validation accuracy improved from 76.76% in Epoch 1 to 87.06% in Epoch 8.
Training loss consistently decreased throughout the training process.
Model Persistence: The trained model's state dictionary was saved as Level3_Advanced_caltech.pth.
Prediction Visualization: The script successfully visualized predictions on sample test images, displaying both the model's predicted class and the true class for comparison.

Insights or Next Steps
The model demonstrates strong learning capabilities, achieving 87.06% validation accuracy with an advanced ResNet50-based architecture. Further optimization could be explored through hyperparameter tuning (e.g., learning rate schedules, optimizer variants) or more aggressive data augmentation.
To thoroughly evaluate the model's generalization, a detailed confusion matrix analysis on the test set could identify specific classes where performance might be lacking, guiding further model or data refinement.

https://colab.research.google.com/drive/1YYihiUaAGu7HlScf_0Xa7zPjNF78WLGH?usp=sharing
