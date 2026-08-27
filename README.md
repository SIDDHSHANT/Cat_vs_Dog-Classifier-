# 🐱🐶 Cat vs Dog Image Classification

A deep learning project that uses a **Convolutional Neural Network (CNN)** built with **PyTorch** to classify images into two categories: **Cat** and **Dog**.

The project downloads a cat-and-dog image dataset from Kaggle, preprocesses the images, trains a CNN model, and allows users to make predictions on new images.

## 📌 Project Overview

This project demonstrates a complete image-classification workflow:

* Downloading a dataset from Kaggle
* Image preprocessing and augmentation
* Splitting data into training, validation, and testing sets
* Building a CNN using PyTorch
* Training the model using the Adam optimizer
* Saving the trained model
* Predicting whether a new image contains a cat or a dog
* Displaying the prediction and confidence score

## 🗂️ Dataset

The project uses the **Dog and Cat Classification Dataset** available on Kaggle.

Dataset:
`bhavikjikadara/dog-and-cat-classification-dataset`

The dataset contains images organized into:

```text
PetImages/
├── Cat/
└── Dog/
```

The notebook creates the following split:

* **80%** Training
* **10%** Validation
* **10%** Testing

A fixed random seed (`42`) is used for reproducibility.

## 🧠 Model Architecture

The CNN consists of three convolutional blocks followed by fully connected layers.

```text
Input Image (128 × 128 × 3)
        ↓
Conv2D (3 → 32) + ReLU
        ↓
Max Pooling
        ↓
Conv2D (32 → 64) + ReLU
        ↓
Max Pooling
        ↓
Conv2D (64 → 128) + ReLU
        ↓
Max Pooling
        ↓
Flatten
        ↓
Linear (128 × 16 × 16 → 256)
        ↓
ReLU
        ↓
Dropout (0.5)
        ↓
Linear (256 → 1)
        ↓
Binary Classification
```

The model uses:

* **Loss:** `BCEWithLogitsLoss`
* **Optimizer:** Adam
* **Learning rate:** `0.001`
* **Batch size:** `32`
* **Epochs:** `10`
* **Input size:** `128 × 128`

## 🔄 Image Preprocessing

Training images are:

* Resized to `128 × 128`
* Randomly horizontally flipped
* Randomly rotated by up to 10 degrees
* Converted to tensors
* Normalized using mean and standard deviation of `0.5`

Validation/test images are resized and normalized without random augmentation.

## ⚙️ Requirements

Install the required Python packages:

```bash
pip install torch torchvision kaggle kagglehub pillow matplotlib
```

Recommended environment:

* Python 3.9+
* PyTorch
* Torchvision
* Kaggle API
* KaggleHub
* Pillow
* Matplotlib

A GPU is recommended for faster training, but the model can also run on a CPU.

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/cat-vs-dog.git
cd cat-vs-dog
```

Replace `YOUR_USERNAME` with your GitHub username.

### 2. Install dependencies

```bash
pip install torch torchvision kaggle kagglehub pillow matplotlib
```

### 3. Open the notebook

Launch Jupyter Notebook or Google Colab:

```bash
jupyter notebook
```

Then open:

```text
cat_vs_dog.ipynb
```

You can also upload the notebook directly to **Google Colab**.

### 4. Configure Kaggle

The notebook uses the Kaggle API to access the dataset.

You will need your Kaggle API credentials (`kaggle.json`) if you follow the Kaggle API setup in the notebook.

Keep your API credentials private and **do not upload `kaggle.json` to GitHub**.

### 5. Train the model

Run the notebook cells to:

1. Download the dataset
2. Prepare the images
3. Create training/validation/testing datasets
4. Build the CNN
5. Train the model
6. Save the trained model

The trained model is saved as:

```text
cats_dogs_cnn.pth
```

## 🔮 Making Predictions

After training, the notebook provides a `predict_image()` function.

Provide the path to an image:

```python
prediction, confidence = predict_image("image.jpg")

print("Prediction:", prediction)
print("Confidence:", f"{confidence * 100:.2f}%")
```

Example output:

```text
Prediction: Dog
Confidence: 94.37%
```

The model uses a probability threshold of `0.5` to distinguish between the two classes.

## 📁 Project Structure

A recommended GitHub repository structure is:

```text
cat-vs-dog/
│
├── cat_vs_dog.ipynb
├── cats_dogs_cnn.pth
├── README.md
├── requirements.txt
└── .gitignore
```

You generally should **not** upload the complete dataset to GitHub because of its size. Download it through Kaggle instead.

## 📦 requirements.txt

You can create a `requirements.txt` containing:

```text
torch
torchvision
kaggle
kagglehub
Pillow
matplotlib
```

Then install everything with:

```bash
pip install -r requirements.txt
```

## ⚠️ Notes

* The notebook is currently designed primarily for a **Google Colab/Jupyter environment**.
* A CUDA-enabled GPU can significantly reduce training time.
* Kaggle credentials should never be committed to the repository.
* The model is a relatively simple CNN and can be improved with techniques such as transfer learning, better augmentation, learning-rate scheduling, and additional evaluation metrics.

## 🔮 Future Improvements

Possible improvements include:

* [ ] Add training and validation accuracy graphs
* [ ] Add validation and test loss tracking
* [ ] Generate a confusion matrix
* [ ] Calculate precision, recall, and F1-score
* [ ] Use transfer learning with ResNet, EfficientNet, or MobileNet
* [ ] Add a web interface using Streamlit or Gradio
* [ ] Improve data augmentation
* [ ] Add early stopping
* [ ] Save the best-performing model
* [ ] Create a separate Python inference script

## 📜 License

This project is intended for educational and experimental purposes.

Check the original dataset's Kaggle license/terms before redistributing the dataset or using it in another project.

## 👤 Author

**Siddhartha Singh**

GitHub: `https://github.com/siddhshant`

---

⭐ If you found this project useful, consider giving the repository a star!
