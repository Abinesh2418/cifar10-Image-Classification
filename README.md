# CIFAR-10 Image Classification

A deep learning project that implements a Convolutional Neural Network (CNN) to classify images from the CIFAR-10 dataset using TensorFlow and Keras.

## 📋 Project Overview

This project demonstrates image classification using a CNN model trained on the CIFAR-10 dataset, which contains 60,000 32x32 color images across 10 different classes:
- Airplane
- Automobile
- Bird
- Cat
- Deer
- Dog
- Frog
- Horse
- Ship
- Truck

## 🚀 Features

- **CNN Architecture**: Multi-layer convolutional neural network with pooling layers
- **Data Preprocessing**: Image normalization for improved training
- **Model Training**: 20 epochs of training with validation
- **Performance Metrics**: Training and testing accuracy evaluation
- **Results Logging**: Automatic saving of accuracy metrics to a text file

## 🛠️ Technologies Used

- **Python**
- **TensorFlow**: Deep learning framework
- **Keras**: High-level neural networks API
- **CIFAR-10 Dataset**: Built-in dataset from Keras

## 📁 Project Structure

After cloning the repository, the root directory will contain the following files:

```
Root Directory/
├── cifar10_Image_Classification.ipynb  # Main Jupyter notebook with CNN implementation
├── model_accuracy.txt                  # Generated file with training/testing accuracy
├── README.md                           # Project documentation (this file)
├── .gitignore                          # Git version control ignore rules
└── requirements.txt                    # Python dependencies (optional)
```

**Note**: The `model_accuracy.txt` file will be automatically generated after running the notebook.

## 🏗️ Model Architecture

The CNN model consists of:
1. **Convolutional Layer 1**: 32 filters (3x3), ReLU activation
2. **Max Pooling Layer 1**: 2x2 pool size
3. **Convolutional Layer 2**: 64 filters (3x3), ReLU activation
4. **Max Pooling Layer 2**: 2x2 pool size
5. **Flatten Layer**: Converts 2D features to 1D
6. **Dense Layer**: 128 neurons, ReLU activation
7. **Output Layer**: 10 neurons, Softmax activation (for 10 classes)

## 📊 Dataset Information

- **Training Samples**: 50,000 images
- **Testing Samples**: 10,000 images
- **Image Size**: 32x32 pixels (RGB)
- **Number of Classes**: 10

## 🎯 How to Run

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Project-1
   ```

2. **Install dependencies**
   ```bash
   pip install tensorflow numpy jupyter
   ```

3. **Run the Jupyter notebook**
   ```bash
   jupyter notebook cifar10_Image_Classification.ipynb
   ```

4. **Execute all cells** to train the model and view results

## 📈 Results

The model's training and testing accuracies are automatically saved to `model_accuracy.txt` after training completes.

## 🔧 Model Configuration

- **Optimizer**: Adam
- **Loss Function**: Sparse Categorical Crossentropy
- **Metrics**: Accuracy
- **Epochs**: 20
- **Validation**: Real-time validation on test data

## 📦 Requirements

```
tensorflow>=2.0.0
numpy>=1.19.0
jupyter>=1.0.0
```

## 🎓 Learning Outcomes

- Understanding CNN architecture for image classification
- Data preprocessing and normalization techniques
- Model training and evaluation with TensorFlow/Keras
- Working with built-in datasets
- Performance metrics analysis

## 🔮 Future Improvements

- Add data augmentation for better generalization
- Implement dropout layers to prevent overfitting
- Experiment with different architectures (ResNet, VGG, etc.)
- Add visualization for training history
- Implement model checkpointing
- Create a prediction interface for custom images

## 📄 License

This project is open source and available for educational purposes.

## 📬 Contact

For any queries or suggestions, feel free to reach out:

📧 **Email**: abineshbalasubramaniyam@example.com  
💼 **LinkedIn**: [linkedin.com/in/abinesh-b-1b14a1290/](https://linkedin.com/in/abinesh-b-1b14a1290/)  
🐙 **GitHub**: [github.com/Abinesh2418](https://github.com/Abinesh2418)
