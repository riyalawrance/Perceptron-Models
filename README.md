# Perceptron Implementation for Logic Gates

## Overview
This project demonstrates the implementation of a simple perceptron neural network to simulate **AND** and **OR** logic gates. It showcases how basic neural networks can learn and replicate fundamental Boolean logic operations.

## Description
A perceptron is the most basic unit of a neural network that makes decisions by weighing input signals. This implementation uses a single-layer perceptron with an activation function to model two classic logic gates:
- **AND Gate**: Outputs 1 only when all inputs are 1
- **OR Gate**: Outputs 1 when at least one input is 1

## Features
- Simple perceptron implementation using NumPy
- Binary step activation function
- Demonstrates logic gate behavior with 3-bit inputs
- Shows how bias affects decision boundaries
- No training required - uses pre-configured weights and biases

## Requirements
```
numpy
```

## Installation
```bash
pip install numpy
```

## Code Structure

### Functions
- **`fn(result)`**: Binary step activation function that returns 1 if result > 0, else 0
- **`perceptron(inputs, weights, bias)`**: Core perceptron function that computes weighted sum and applies activation

### Parameters
- **Inputs**: 8 possible combinations of 3-bit binary inputs (000 to 111)
- **Weights**: [1, 1, 1] - equal weights for all inputs
- **AND Bias**: -2.5 (requires multiple inputs to activate)
- **OR Bias**: -0.5 (easier to activate with fewer inputs)

## How It Works

### Mathematical Model
```
Output = activation(w₁x₁ + w₂x₂ + w₃x₃ + bias)
```
Where:
- w = weights
- x = inputs
- activation = step function

### Decision Boundary
- **AND Gate**: Sum of inputs must exceed 2.5 → requires at least 3 inputs of 1
- **OR Gate**: Sum of inputs must exceed 0.5 → requires at least 1 input of 1

## Usage
Simply run the Python script:
```bash
python perceptron_logic_gates.py
```

## Expected Output
```
AND Gate Outputs

inputs:[0 0 0]	Output:0
inputs:[0 0 1]	Output:0
inputs:[0 1 0]	Output:0
inputs:[0 1 1]	Output:0
inputs:[1 0 0]	Output:0
inputs:[1 0 1]	Output:0
inputs:[1 1 0]	Output:0
inputs:[1 1 1]	Output:1

OR Gate Outputs

inputs:[0 0 0]	Output:0
inputs:[0 0 1]	Output:1
inputs:[0 1 0]	Output:1
inputs:[0 1 1]	Output:1
inputs:[1 0 0]	Output:1
inputs:[1 0 1]	Output:1
inputs:[1 1 0]	Output:1
inputs:[1 1 1]	Output:1
```

## Key Concepts Demonstrated
1. **Perceptron Architecture**: Single-layer neural network
2. **Activation Function**: Binary step function for classification
3. **Bias Term**: Shifts decision boundary to model different logic gates
4. **Linear Separability**: Shows how perceptrons can solve linearly separable problems

## Limitations
- Cannot solve XOR gate (not linearly separable)
- No learning/training algorithm implemented
- Fixed weights and biases

## Extensions
This code can be extended to:
- Implement NAND and NOR gates
- Add a training algorithm (perceptron learning rule)
- Visualize decision boundaries
- Attempt XOR with multi-layer perceptron (MLP)

## Author
Riya Lawrance  
Student at Rajiv Gandhi Institute of Technology, Kottayam

## License
Open source - feel free to use and modify for educational purposes.

## References
- Perceptron: The first neural network model (Rosenblatt, 1958)
- Boolean logic gates in neural networks
- Supervised learning with perceptrons
