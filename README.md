# MNIST Handwritten Digit Recognizer

A neural network built with PyTorch that reads handwritten digits (0 to 9).

## Approach
- Dataset: MNIST, 60,000 training images and 10,000 test images (28x28 pixels)
- Network: Flatten, Linear(784, 128), ReLU, Linear(128, 10), a total of 101,770 weights
- Loss: CrossEntropyLoss, Optimizer: Adam (learning rate 0.001)
- Trained for 3 epochs with batches of 64

## Results
- Test accuracy: ~97% (random guessing would be 10%)

![Confusion matrix](digits_confusion_matrix.png)

## Error analysis
- 4 and 9 were confused most often because both have a loop and a vertical stroke
- Some mistakes (for example a 2 predicted as 7) are hard to read even for a human

![Mistakes](digits_mistakes.png)

## What I learned
- A learning rate of 1.0 made the network diverge, with accuracy below 10%, worse than random
- Reading mistakes teaches more than reading the accuracy

## Limitations
- Simple fully connected network that ignores the 2D shape of images
- A convolutional network (CNN) would likely score above 98.5%

## Tools
Python, PyTorch, torchvision, scikit-learn, Matplotlib
