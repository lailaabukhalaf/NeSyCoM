# NeSyCoM
This repository contains the implementation of NeSyCoM (Neuronal-Synaptic Co-Modulatory Learning), a novel neural network framework that combines traditional CNN/MLP architectures with Kolmogorov-Arnold Networks (KANs) through biologically-inspired dynamic learning mechanisms.



# Key Features

* Hybrid Architecture: Integrates CNN feature extraction with KAN-based classification layers
* Dynamic Parameter Coordination: Implements push-pull dynamics to coordinate learning between synaptic weights and learnable activation functions
* Multiple Controller Variants: Five different control strategies for adaptive learning rate modulation
* Interpretable Learning: Provides enhanced model interpretability through specialized neural pathways
* Cross-Validation Framework: Comprehensive evaluation with statistical validation and sensitivity analysis


## Architecture Components


<img width="5466" height="7554" alt="archeticture drawio" src="https://github.com/user-attachments/assets/68ebf48e-78d7-465c-a41e-42b834947447" />


### Core Models

* Pure CNN: Baseline convolutional neural network for CIFAR-10
* CNN-KAN Hybrid: CNN feature extraction + KAN classification layer
* NeSyCoM Controllers: Five controller variants implementing different coordination strategies

### NeSyCoM Controller Methods :

1- Push-Pull Dynamics: Balances fast/slow parameter groups through homeostatic control
2- Uniform Slowing: Applies consistent slowing to all fast-changing parameters
3- Binary Selection: Uses decisive binary selection for parameter prioritization
4- Enhanced Dual-Slowing: Implements dual-layer slowing mechanisms
5- Value-Gated: Direct parameter value modulation


<img width="8232" height="5940" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/d035eea3-e738-41de-8489-9bd1f68d9613" />

## Technical Implementation
### Parameter Grouping

- KAN Weights: Linear transformation parameters in KAN layers
- Spline Coefficients: B-spline shape parameters for learnable activations
- Scale Parameters: Activation magnitude control parameters

### Volatility Monitoring

* Dual-timescale exponential moving averages (β = 0.9 for short-term, β = 0.99 for long-term)
* Parameter volatility ratios for adaptive learning rate adjustment
* Smooth transition functions for stable parameter regime classification

### Grid Management

- Fixed grid initialization for stable KAN operation
- Input normalization strategies for CNN-KAN integration


## Datasets and Evaluation
### Supported Datasets

* Iris: Structured data classification (3 classes, 4 features)
* CIFAR-10: Image classification (10 classes, 32×32×3 images)



