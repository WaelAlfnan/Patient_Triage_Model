# 🏥 Patient Triage Expert System

## 📌 Project Overview
The **Patient Triage Expert System** is an AI-driven healthcare solution built using Deep Learning and Neural Networks. The system acts as a virtual medical assistant that analyzes a patient's reported symptoms and performs a **Binary Classification** to determine the priority of the case:
- **🚨 Emergency (1):** Requires immediate medical attention (e.g., suspected heart attack).
- **✅ Routine (0):** Non-life-threatening, standard medical consultation (e.g., common cold or allergy).

This project demonstrates the practical application of AI in healthcare, optimizing clinic workflows and prioritizing patient care efficiently.

---

## 📊 Dataset
The model was trained on a highly reliable and fully documented **Disease Symptom Prediction Dataset** obtained from **Kaggle**. The dataset contains thousands of patient records mapping **134 unique medical symptoms** to various conditions, which were carefully categorized into "Urgent" and "Routine" cases to train the triage logic.

---

## 🧠 Model Architecture
The core of this expert system is an Artificial Neural Network (ANN) built using the **Keras** library. The architecture follows a strict scientific methodology:
- **Input Layer:** Accepts an array of **134** binary features (representing the presence `1` or absence `0` of specific medical symptoms).
- **Hidden Layers:** Two dense layers, each containing **32 neurons** with the **ReLU** activation function to capture complex non-linear relationships.
- **Output Layer:** A single neuron utilizing the **Sigmoid** activation function to output a probability score between 0 and 1.
- **Compilation Metrics:** The model is optimized using Stochastic Gradient Descent (`optimizer='sgd'`) and calculates loss using `binary_crossentropy`.

---

## 📈 Results & Performance
The model achieved outstanding results during both the training and evaluation phases:
- **Test Accuracy:** **100%**
- **Model Generalization:** The visualized loss and accuracy curves demonstrate a smooth learning process with perfectly converging training and validation metrics, indicating **zero overfitting** and excellent generalization to new, unseen patient data.

---

## 🚀 How to Use
The fully trained model has been exported and saved as `binary_triage_model.h5` for seamless integration into other applications (such as a .NET Backend or a SaaS Clinic Management System).

**Inference Workflow:**
1. Load the pre-trained model using Keras: `load_model('binary_triage_model.h5')`.
2. Map the patient's selected symptoms to a binary array matching the 134 input features.
3. Pass the array to the model's prediction function. 
4. The system will return an immediate triage decision (`> 0.5` = Emergency, `<= 0.5` = Routine) alongside an **AI Confidence Score** representing the network's certainty.
