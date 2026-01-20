# 🔢 MNIST Digit Recognition with PyTorch

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-blue.svg" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-2.0+-red.svg" alt="PyTorch">
  <img src="https://img.shields.io/badge/Accuracy-97%25+-green.svg" alt="Accuracy">
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License">
</p>

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/2/27/MnistExamples.png" alt="MNIST Examples" width="400">
</p>

## 📖 Overview

A deep learning project that recognizes handwritten digits (0-9) using a Neural Network built with PyTorch. Trained on the famous **MNIST dataset** containing 70,000 images of handwritten digits.

## ✨ Features

- 🧠 **Neural Network** with 3 fully connected layers
- 📊 **97%+ Accuracy** on test dataset
- 🚀 **GPU Support** (CUDA compatible)
- 📈 **Real-time Prediction** on custom images
- 💾 **Model Saving/Loading** functionality

## 🏗️ Model Architecture

```
Input Layer (784) → Hidden Layer (128) → Hidden Layer (64) → Output Layer (10)
         ↓                  ↓                   ↓                  ↓
    28x28 pixels         ReLU              ReLU           LogSoftmax
```

| Layer | Input | Output | Activation |
|-------|-------|--------|------------|
| Linear 1 | 784 | 128 | ReLU |
| Linear 2 | 128 | 64 | ReLU |
| Linear 3 | 64 | 10 | LogSoftmax |

## 🚀 Quick Start

### Prerequisites

- Python 3.8+
- pip

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/mnist-digit-recognizer.git
   cd mnist-digit-recognizer
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the notebook**
   ```bash
   jupyter notebook mnis_project.ipynb
   ```

## 📁 Project Structure

```
mnist-digit-recognizer/
│
├── 📓 mnis_project.ipynb    # Main Jupyter notebook
├── 📄 requirements.txt      # Python dependencies
├── 📄 README.md             # Project documentation
├── 📄 .gitignore            # Git ignore file
└── 📁 data/                 # MNIST dataset (auto-downloaded)
```

## 📊 Results

| Metric | Value |
|--------|-------|
| Training Epochs | 5 |
| Batch Size | 64 |
| Learning Rate | 0.001 |
| Optimizer | Adam |
| Test Accuracy | ~97% |

## 🛠️ Technologies Used

- **PyTorch** - Deep Learning Framework
- **Torchvision** - Dataset & Transforms
- **Matplotlib** - Visualization
- **NumPy** - Numerical Computing

## 📈 Training Progress

```
Epoch [1/5], Loss: 0.XXXX
Epoch [2/5], Loss: 0.XXXX
Epoch [3/5], Loss: 0.XXXX
Epoch [4/5], Loss: 0.XXXX
Epoch [5/5], Loss: 0.XXXX
Test Accuracy: ~97%
```

## 🔮 Future Improvements

- [ ] Add CNN (Convolutional Neural Network) for better accuracy
- [ ] Create a web interface using Streamlit/Gradio
- [ ] Add data augmentation
- [ ] Implement dropout for regularization
- [ ] Deploy model as REST API

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Pawan**

- GitHub: [@Pawan941394](https://github.com/pawan941394)

---

<p align="center">
  ⭐ Star this repo if you found it helpful!
</p>
