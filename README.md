# djl-cifar10-classifier

# CIFAR-10 Image Classifier with Deep Java Library (DJL)

A beginner machine-learning project built with Java and DJL to train an
image-classification model on the CIFAR-10 dataset.

## What I built

This project:

- Loads the CIFAR-10 dataset
- Prepares images for training and validation
- Builds a deep-learning classification model
- Trains the model using DJL and the MXNet engine
- Tracks accuracy and Softmax Cross-Entropy Loss
- Evaluates performance on a validation set

## Results

| Epoch | Train accuracy | Validation accuracy | Validation loss |
|---|---:|---:|---:|
| 1 | 0.47 | 0.56 | 1.26 |
| 2 | 0.64 | 0.68 | 0.95 |

Training was performed on CPU.

## What I learned

- How a deep-learning training loop works
- The difference between training and validation accuracy
- Why loss decreases as a model learns
- How DJL provides a Java API for deep learning
- How classification models use softmax cross-entropy loss and accuracy

## Tech stack

- Java
- Deep Java Library (DJL)
- MXNet engine
- Gradle
- CIFAR-10 dataset

## Attribution

This project was completed as a guided learning exercise through Educative.
The implementation, documentation, notes, and any modifications in this
repository are my own.

## Running the project

```bash
./gradlew run
```

## Certificate

I completed the associated Educative project and received a completion
certificate.
