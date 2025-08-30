
# 🌾 Rice Leaf Disease Detection

Early and accurate detection of rice leaf diseases is essential to protect crops, improve yield, and support farmers.
This project applies **Deep Learning (CNNs)** to automatically classify rice leaf images into multiple disease categories.

---

##  Overview

* **Goal** → The project aims to build a machine learning model that can identify rice leaf diseases from images.
* **Dataset** → The dataset contains rice leaf images categorized into three major disease classes.
* **Output** → The final model predicts the disease type for any given rice leaf image.

---

##  Key Features

* **End-to-End Pipeline** → The notebook covers all steps from data loading, preprocessing, training, to evaluation.
* **Performance Visualization** → Training and validation curves help analyze learning progress.
* **Multi-Class Classification** → The model can classify between different rice leaf diseases, not just healthy vs unhealthy.
* **Reusable Model** → The trained model can later be deployed in mobile or web-based applications for real-world use.

---

##  Tech Stack

* **Python** → The programming language used to implement the full pipeline.
* **TensorFlow / Keras** → Frameworks used for building and training the deep learning model.
* **NumPy & Pandas** → Libraries used for handling arrays, tabular data, and preprocessing.
* **Matplotlib & Seaborn** → Used for plotting graphs and visualizing model performance.
* **Scikit-learn** → Provides utilities for splitting data and evaluating the model.
* **Jupyter Notebook** → Interactive environment used to write and execute the code.

---

##  Dataset Details

* **Bacterial Leaf Blight** → A disease caused by bacteria that creates yellow lesions on rice leaves.
* **Brown Spot** → A fungal disease that produces brown lesions and affects photosynthesis.
* **Leaf Smut** → A fungal infection that creates black spots and reduces plant health.

 **Dataset Folder Structure**:

```
data/
│── Bacterial leaf blight/
│── Brown spot/
│── Leaf smut/
```

Each folder contains images of rice leaves belonging to that disease class.

---

##  Workflow

1. **Data Loading & Preprocessing** → Images are loaded, resized, and normalized for model input.
2. **Model Building** → A CNN architecture with convolution, pooling, and dense layers is defined.
3. **Training** → The model is trained using the Adam optimizer and categorical crossentropy loss.
4. **Evaluation** → Training history is analyzed through accuracy and loss plots.
5. **Prediction** → The trained model can predict the class of a new rice leaf image.

---

##  Results

* **Training Accuracy** → The CNN model achieves strong accuracy on training data, showing good learning ability.
* **Validation Accuracy** → Performance on unseen validation data demonstrates generalization capability.
* **Test Accuracy** → Final evaluation confirms the model’s effectiveness in classifying rice leaf diseases.

 Accuracy and loss curves provide insights into how well the model converges during training.

---

##  Future Scope

* **Transfer Learning** → Pre-trained models such as VGG16 or ResNet can boost accuracy.
* **Data Augmentation** → Techniques like rotation and zooming can help the model generalize better.
* **Deployment** → A web or mobile app can be developed for farmers to upload leaf images and get predictions.
* **Expanded Dataset** → More disease types and larger datasets can further improve robustness.


