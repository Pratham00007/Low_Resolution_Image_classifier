# Image Classifier - CIFAR-10 CNN Model

## 📋 Project Overview

This is a Convolutional Neural Network (CNN) based image classifier trained on the CIFAR-10 dataset. The model can classify images into **10 different categories** with impressive accuracy, despite being trained on low-resolution 32x32 pixel images.

## 🎯 Classification Categories

The model can identify the following 10 object classes:
- ✈️ **Plane**
- 🚗 **Car**
- 🐦 **Bird**
- 🐱 **Cat**
- 🦌 **Deer**
- 🐕 **Dog**
- 🐸 **Frog**
- 🐴 **Horse**
- 🚢 **Ship**
- 🚚 **Truck**

## 🚀 Key Features

- **Low-Resolution Training**: Model trained on 32x32 pixel images
- **High Accuracy**: Achieves great accuracy even with limited training epochs
- **Fast Training**: Optimized with only **5-10 epochs** for efficient learning
- **Pre-trained Model**: Includes saved model (`Image_classifier.h5`) ready for inference
- **Real-world Testing**: Can classify custom images from the internet

## 🏗️ Model Architecture

The CNN architecture consists of:

```
1. Conv2D Layer (32 filters, 3x3 kernel, ReLU activation)
2. MaxPooling2D (2x2)
3. Conv2D Layer (64 filters, 3x3 kernel, ReLU activation)
4. MaxPooling2D (2x2)
5. Conv2D Layer (64 filters, 3x3 kernel, ReLU activation)
6. Flatten Layer
7. Dense Layer (64 units, ReLU activation)
8. Output Dense Layer (10 units, Softmax activation)
```

The model uses:
- **Optimizer**: Adam
- **Loss Function**: Sparse Categorical Crossentropy
- **Training Epochs**: 5-10 (configurable)

## 📊 Performance

- **Training Data**: 20,000 images (reduced for faster training)
- **Testing Data**: 4,000 images
- **Input Shape**: 32x32x3 (RGB images)
- **Accuracy**: High accuracy achieved with minimal epochs
- **Potential**: Can perform significantly better with more training epochs

> Note: The model demonstrates excellent performance despite using low-resolution images and limited training time, showing the power of well-designed CNN architectures.

## 🛠️ Technologies Used

- **Python 3.x**
- **TensorFlow / Keras**: Deep learning framework
- **NumPy**: Numerical computations
- **Pandas**: Data manipulation
- **Matplotlib**: Visualization
- **OpenCV (cv2)**: Image processing for testing custom images
- **CIFAR-10 Dataset**: Training and testing data

## 📁 Project Structure

```
image_classifier/
│
├── image_classifier.ipynb      # Main Jupyter notebook with code
├── Image_classifier.h5         # Trained model (saved weights)
├── readme.md                   # Project documentation
└── images_to_test/             # Folder for custom test images
```

## 🖼️ Google Colab Reference

Below is the project structure from Google Colab where this model was originally trained:

![Google Colab Structure](image.png)

## 🎓 Training Process

1. **Data Loading**: CIFAR-10 dataset loaded directly from Keras
2. **Normalization**: Image pixel values scaled from 0-255 to 0-1
3. **Data Reduction**: Training set reduced to 20,000 images for faster training
4. **Model Compilation**: Adam optimizer with sparse categorical crossentropy
5. **Training**: Model trained for 5-10 epochs with validation
6. **Evaluation**: Model accuracy and loss measured on test set
7. **Saving**: Trained model saved as `Image_classifier.h5`

## 🔍 Usage

### Training the Model (Optional)

If you want to retrain the model, uncomment the training code blocks in the notebook:

```python
# Define model architecture
model = models.Sequential()
# ... add layers ...

# Compile model
model.compile(optimizer='adam', 
              loss='sparse_categorical_crossentropy', 
              metrics=['accuracy'])

# Train model
model.fit(training_images, training_labels, 
          epochs=10, 
          validation_data=(testing_images, testing_labels))

# Save trained model
model.save('Image_classifier.h5')
```

### Using Pre-trained Model

```python
import cv2 as cv
import numpy as np
from tensorflow.keras import models

# Load saved model
model = models.load_model('Image_classifier.h5')

# Load and preprocess image (must be 32x32 pixels)
img = cv.imread('images_to_test/car.jpg')
img = cv.cvtColor(img, cv.COLOR_BGR2RGB)

# Make prediction
prediction = model.predict(np.array([img])/255)
index = np.argmax(prediction)

class_names = ['Plane','Car','Bird','Cat','Deer',
               'Dog','Frog','Horse','Ship','Truck']
print(f"Prediction: {class_names[index]}")
```

## 📸 Testing with Custom Images

1. Resize your test images to **32x32 pixels**
2. Place images in the `images_to_test/` folder
3. Load and preprocess the image using OpenCV
4. Use the model to predict the class

## 🎯 Future Improvements

- [ ] Train with full dataset (50,000 training images)
- [ ] Increase training epochs for better accuracy
- [ ] Add data augmentation for improved generalization
- [ ] Implement transfer learning with pre-trained models
- [ ] Add confusion matrix visualization
- [ ] Support for higher resolution images
- [ ] Web interface for easy image classification

## 📝 Notes

- **Image Resolution**: All images are processed at 32x32 pixels
- **Training Time**: Reduced dataset allows for faster experimentation
- **Accuracy Trade-off**: Model prioritizes training speed over maximum accuracy
- **Scalability**: Architecture can easily handle full dataset with more compute resources


## Output Snapshot

![alt text](image-1.png)

## 📄 License

This project is open-source and available for educational purposes.

## 🤝 Contributing

Feel free to fork this project and submit pull requests for improvements!

---

**Built with ❤️ using TensorFlow and Keras**