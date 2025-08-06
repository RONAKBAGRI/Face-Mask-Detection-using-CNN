# 😷 Face Mask Detection using CNN

This project uses a **Convolutional Neural Network (CNN)** to detect whether a person is wearing a **face mask** or not. It uses a public dataset of masked and unmasked face images to build an intelligent system that can accurately classify input images. The model is trained on preprocessed 128×128 RGB images and achieves excellent accuracy on unseen test data.

---

## 📂 Dataset

- **Source:** [Kaggle - Face Mask Dataset](https://www.kaggle.com/datasets/omkargurav/face-mask-dataset)  
- **Total Images Used:** 7,553  
- **Training Samples:** ~6,042  
- **Testing Samples:** ~1,511  
- **Image Dimensions:** 128 × 128 pixels  
- **Channels:** RGB (3 channels)  
- **Labels:**  
  - **With Mask → 0**  
  - **Without Mask → 1**

---

## 🚀 Workflow

### 1. **Import Dependencies**
- `NumPy`, `Matplotlib`, `PIL`, `OpenCV`
- `TensorFlow`, `Keras`
- `sklearn.model_selection` for `train_test_split`

### 2. **Data Preprocessing**
- Download dataset using **Kaggle API**
- Extract and resize images to 128×128 pixels  
- Convert all images to RGB format  
- Normalize pixel values to [0, 1]  
- Assign labels:  
  - `with_mask` → 0  
  - `without_mask` → 1  
- Combine data and labels into NumPy arrays  
- Split into training and test sets (80:20)

### 3. **Model Building**
- Construct a custom CNN architecture:
  - **Conv2D → ReLU → MaxPooling2D** (×2 layers)
  - **Flatten → Dense(128) → Dropout(0.5)**
  - **Dense(64) → Dropout(0.5)**
  - **Output Layer → Dense(2) with sigmoid**
- Compile with:
  - **Loss:** `sparse_categorical_crossentropy`  
  - **Optimizer:** `Adam`  
  - **Metric:** `Accuracy`

### 4. **Train the Model**
- Train for 5 epochs  
- Use 10% of training data as validation  
- Plot training and validation accuracy/loss

### 5. **Evaluate Performance**
- Evaluate on test set using `.evaluate()`  
- Predict individual input images

---

## 📊 Results

- **Training Accuracy:** 0.9307  
- **Validation Accuracy:** 0.9283  
- **Test Accuracy:** 0.9272  
- **Test Loss:** 0.2008  
- CNN model trained on facial images showed strong classification capability with minimal overfitting.

---

## 📌 Technologies Used

- Python  
- Google Colab / Jupyter Notebook  
- NumPy, Matplotlib, PIL, OpenCV  
- TensorFlow / Keras  
- Kaggle API for dataset download  

---

## 🔑 Key Learnings

- Built a complete CNN pipeline for binary image classification  
- Learned to resize and normalize raw image data  
- Handled custom image labeling with directory structures  
- Applied dropout to prevent overfitting  
- Evaluated performance using visual plots and metrics  

---

## 📥 How to Run

1️⃣ **Clone this repository:**

```bash
git clone https://github.com/RONAKBAGRI/Face-Mask-Detection-using-CNN.git
```

2️⃣ **Install dependencies:**
```bash
pip install numpy matplotlib opencv-python tensorflow kaggle pillow
```

3️⃣ **Run the notebook:**
```bash
jupyter notebook Face_Mask_Detection_using_CNN.ipynb
```