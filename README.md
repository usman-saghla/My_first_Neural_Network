# Building My First Neural Network

A simple neural network implementation from scratch using NumPy to learn the function `f(x, z) = 2x - 3z + 5`.

## 📋 Project Overview

This project demonstrates the fundamentals of neural networks by implementing a basic feedforward neural network without using any deep learning frameworks. The network learns to approximate a linear function through gradient descent optimization.

## 🎯 What the Network Learns

The neural network is trained to learn the relationship:
```
target = 2 * x - 3 * z + 5 + noise
```

Where:
- `x` and `z` are input features (randomly generated between -10 and 10)
- The target function is a linear combination of the inputs
- Noise is added to make the learning task more realistic

## 🏗️ Architecture

- **Input Layer**: 2 neurons (for x and z values)
- **Output Layer**: 1 neuron (predicts the target value)
- **Activation Function**: Linear (no activation function)
- **Loss Function**: Mean Squared Error (MSE)
- **Optimization**: Gradient Descent

## 📊 Results

After training for 100 epochs:
- **Final Weights**: [1.998, -3.004] (close to target [2, -3])
- **Final Bias**: 4.904 (close to target 5)
- **Test Loss**: 0.0046 (very low error on unseen data)

## 🚀 Getting Started

### Prerequisites

Make sure you have the following Python packages installed:

```bash
pip install numpy matplotlib
```

### Running the Project

1. Clone this repository:
```bash
git clone <your-repo-url>
cd Building-My-First-Neural-Network
```

2. Open the Jupyter notebook:
```bash
jupyter notebook My_first_NN_from_scratch_using_numpy.ipynb
```

3. Run all cells to see the neural network training process

## 📈 Key Learning Points

1. **Data Generation**: Creating synthetic training data with known relationships
2. **Weight Initialization**: Random initialization within a small range
3. **Forward Propagation**: Computing predictions using matrix operations
4. **Loss Calculation**: Measuring prediction accuracy with MSE
5. **Gradient Computation**: Calculating derivatives for weight updates
6. **Backpropagation**: Updating weights using gradient descent
7. **Model Evaluation**: Testing on unseen data to verify generalization

## 🔧 Implementation Details

### Training Process
- **Observations**: 1,000 training samples
- **Learning Rate**: 0.02
- **Epochs**: 100
- **Initialization Range**: ±0.1

### Key Mathematical Operations
- **Forward Pass**: `output = inputs @ weights + bias`
- **Loss**: `MSE = sum((outputs - targets)²) / (2 * observations)`
- **Gradients**: Computed using chain rule
- **Weight Update**: `weights -= learning_rate * gradient`

## 📊 Visualizations

The notebook includes several visualizations:
- 3D scatter plot of training data
- Loss curve over training epochs
- Comparison of predictions vs actual targets
- Test results visualization

## 🎓 Educational Value

This project is perfect for:
- Understanding neural network fundamentals
- Learning gradient descent optimization
- Practicing NumPy operations
- Visualizing machine learning concepts
- Building intuition about how neural networks learn

## 📝 File Structure

```
Building-My-First-Neural-Network/
├── README.md
└── My_first_NN_from_scratch_using_numpy.ipynb
```

## 🤝 Contributing

Feel free to fork this project and experiment with:
- Different learning rates
- Various activation functions
- More complex target functions
- Additional hidden layers
- Different optimization algorithms

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

This project was created as part of "The Data Science Course Complete Data Science Bootcamp 2025" to demonstrate fundamental neural network concepts.
