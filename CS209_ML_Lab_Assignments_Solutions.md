# BHU MCA – CS209 Machine Learning Lab Assignments
## Complete solutions, explanations, Python code and installation guide

This guide is based on the uploaded **Machine Learning (CS209) Lab Assignment-I and Lab Assignment-II**.

---

# Python setup and library installation

## 1. Check Python

Open a terminal and run:

```bash
python3 --version
```

If Python is not installed, install Python 3 using your operating system's package manager or the official Python website.

## 2. Create and activate a virtual environment

```bash
python3 -m venv ml_env
source ml_env/bin/activate
```

On Windows Command Prompt:

```bat
py -m venv ml_env
ml_env\Scripts\activate
```

## 3. Upgrade pip

```bash
python -m pip install --upgrade pip
```

## 4. Install the libraries

For Assignment I:

```bash
python -m pip install numpy matplotlib
```

For Assignment II VGG16 practical:

```bash
python -m pip install tensorflow pillow numpy matplotlib
```

You can install everything together:

```bash
python -m pip install numpy matplotlib tensorflow pillow
```

## 5. Verify installation

```bash
python -c "import numpy, matplotlib, tensorflow; print('Libraries installed successfully')"
```

TensorFlow requires a compatible Python version and operating environment. If installation fails, check the current TensorFlow installation guide. The pretrained VGG16 weights and the example image also require an internet connection for their first download.

---

# Assignment I – Polynomial Approximation and Neural Networks

## Question 1 – Polynomial approximation of a rational function

The given function is:

\[
g(x)=\frac{(x-2)(2x+1)}{1+x^2},\qquad -6\leq x\leq12
\]

The tasks are to plot the function, choose 15 sample points, approximate it using different polynomial degrees, predict at points other than the selected samples, calculate pointwise error, explain the effect of variation, and plot SSE against polynomial degree.

## 1.1 Theory

A polynomial approximation represents a function using a polynomial:

\[
P(x)=a_0+a_1x+a_2x^2+\cdots+a_nx^n
\]

The degree \(n\) controls the flexibility of the polynomial. A low-degree polynomial may not follow a curved function closely. A very high-degree polynomial can oscillate and behave poorly between sample points, a problem often associated with overfitting or numerical instability.

Sum of Squared Errors:

\[
SSE=\sum_{i=1}^{n}(y_i-\hat y_i)^2
\]

Here, \(y_i\) is the true value and \(\hat y_i\) is the predicted value. Smaller SSE means a closer fit on the points being evaluated.

## 1.2 Complete Python program

The program selects 15 random points using a fixed seed, fits degrees 1 through 14, evaluates on a dense test grid with the selected sample locations excluded, plots several approximations, prints SSE, and plots SSE versus degree.

```python
import numpy as np
import matplotlib.pyplot as plt

# Original rational function
def g(x):
    return ((x - 2) * (2 * x + 1)) / (1 + x**2)


# Plotting points
x_plot = np.linspace(-6, 12, 1000)
y_plot = g(x_plot)

# Select 15 random sample points
np.random.seed(42)
x_sample = np.sort(np.random.uniform(-6, 12, 15))
y_sample = g(x_sample)

# Plot original function and selected samples
plt.figure(figsize=(10, 5))
plt.plot(x_plot, y_plot, label="Original function")
plt.scatter(x_sample, y_sample, color="red", label="15 sample points")
plt.xlabel("x")
plt.ylabel("g(x)")
plt.title("Original Rational Function and Sample Points")
plt.legend()
plt.grid(True)
plt.show()

# Create test points and exclude selected sample locations
x_test_all = np.linspace(-6, 12, 1000)
mask = np.ones(len(x_test_all), dtype=bool)

for point in x_sample:
    mask &= ~np.isclose(x_test_all, point, atol=1e-8)

x_test = x_test_all[mask]
y_test = g(x_test)

# Fit polynomials of degrees 1 to 14
degrees = list(range(1, 15))
sse_values = []

plt.figure(figsize=(12, 6))
plt.plot(x_plot, y_plot, color="black", linewidth=2,
         label="Original function")

for degree in degrees:
    # Polynomial.fit scales the domain internally for better numerical stability
    polynomial = np.polynomial.Polynomial.fit(
        x_sample, y_sample, degree
    )

    # Predict at points not used for fitting
    y_pred = polynomial(x_test)

    # Pointwise error and test SSE
    error = y_test - y_pred
    sse = np.sum(error ** 2)
    sse_values.append(sse)

    print(f"Degree {degree}: Test SSE = {sse:.6f}")

    if degree in [1, 2, 3, 5, 10, 14]:
        plt.plot(x_plot, polynomial(x_plot), label=f"Degree {degree}")

plt.scatter(x_sample, y_sample, color="red", label="Sample points")
plt.xlabel("x")
plt.ylabel("g(x)")
plt.title("Polynomial Approximations of Different Degrees")
plt.legend()
plt.grid(True)
plt.show()

# Plot test SSE against polynomial degree
plt.figure(figsize=(8, 5))
plt.plot(degrees, sse_values, marker="o")
plt.xlabel("Polynomial Degree")
plt.ylabel("Test Sum of Squared Errors")
plt.title("Test SSE vs Polynomial Degree")
plt.grid(True)
plt.show()

# Print pointwise errors for degree 5 as an example
poly5 = np.polynomial.Polynomial.fit(x_sample, y_sample, 5)
prediction = poly5(x_test)
pointwise_error = y_test - prediction

print("\nPointwise errors for degree 5:")
for xi, actual, predicted, err in zip(
    x_test, y_test, prediction, pointwise_error
):
    print(
        f"x={xi:8.3f}  actual={actual:9.5f}  "
        f"predicted={predicted:9.5f}  error={err:9.5f}"
    )
```

## 1.3 Code explanation

- `g(x)` defines the exact rational function from the assignment.
- `np.linspace(-6, 12, 1000)` creates many points for a smooth graph.
- `np.random.uniform(-6, 12, 15)` selects 15 random sample locations.
- `np.random.seed(42)` makes the same sample points appear each time the program runs.
- `Polynomial.fit(x_sample, y_sample, degree)` finds a least-squares polynomial of the requested degree. It scales the fitting domain internally, which helps numerical stability.
- `polynomial(x_test)` predicts values at points not used to fit the polynomial.
- `error = y_test - y_pred` calculates pointwise error.
- `np.sum(error ** 2)` calculates SSE.
- The final graph shows how test SSE changes with polynomial degree.

The same random seed and selection method should be used in Question 2 so the neural network uses the same 15 input samples.

## 1.4 Effect of variation in the function

- Where the function changes slowly, a low-degree polynomial may approximate it reasonably well.
- Where the function changes rapidly, a more flexible polynomial may be required.
- If sample points do not represent a rapidly changing region, predictions there can be poor.
- A high-degree polynomial can oscillate, especially near the boundaries.
- Increasing polynomial degree does not guarantee lower error on unseen points.

**Conclusion:** Choose a degree that balances fitting the sample data and predicting unseen points. The best degree is not automatically the highest degree.

---

## Question 2 – Approximation using a Multi-Layer Feed Forward Neural Network (MLNN)

The same function is approximated using a neural network:

\[
g(x)=\frac{(x-2)(2x+1)}{1+x^2}
\]

### Given specifications

| Setting | Required value |
|---|---|
| Hidden layers | One |
| Network A hidden units | 3 |
| Network B hidden units | 12 |
| Hidden activation | tanh, slope 1 |
| Output activation | Linear |
| Training samples | Same 15 samples as Question 1 |
| Noise | Zero-mean normal |
| Noise variance | 0.25 |
| Learning rates | 0.05 and 0.01 |
| Initial weights | Uniform from -0.2 to +0.2 |
| Training algorithm | Backpropagation |

Four networks are trained: 3 hidden units with each learning rate, and 12 hidden units with each learning rate.

## 2.1 Neural network structure

```text
Input x  --->  Hidden layer (3 or 12 tanh neurons)  --->  Linear output g(x)
```

A feed-forward network sends information from input to hidden layer and then to output. It does not send activations backwards during prediction. Backpropagation sends error gradients backwards during training.

### Tanh activation

\[
\tanh(z)=\frac{e^z-e^{-z}}{e^z+e^{-z}}
\]

Its output lies between -1 and +1. Its derivative is:

\[
\tanh'(z)=1-\tanh^2(z)
\]

The assignment specifies slope 1, so the standard `np.tanh()` is used.

### Linear output

The output activation is:

\[
f(z)=z
\]

A linear output is suitable for predicting a continuous numerical function.

### Noise

The assignment requires zero-mean normal noise with variance 0.25.

\[
Noise\sim N(0,0.25)
\]

Standard deviation is the square root of variance:

\[
\sigma=\sqrt{0.25}=0.5
\]

Python:

```python
noise = np.random.normal(0, 0.5, 15)
y_noisy = y_sample + noise
```

### Backpropagation

Backpropagation calculates how each weight contributed to the output error. The weights are then updated in the direction that reduces error:

\[
W_{new}=W_{old}-\eta\frac{\partial SSE}{\partial W}
\]

Here, \(\eta\) is the learning rate.

- Learning rate 0.05 makes larger updates.
- Learning rate 0.01 makes smaller updates.

A high learning rate can be faster but may be unstable. A low learning rate can be slower.

## 2.2 Complete Python program – manual backpropagation

This implementation explicitly performs forward propagation, calculates SSE, computes gradients, and updates weights and biases. Input values are scaled to approximately [-1, 1] to improve numerical stability. The network still learns the original function using the same 15 x sample points.

```python
import numpy as np
import matplotlib.pyplot as plt

# 1. Original function
def g(x):
    return ((x - 2) * (2 * x + 1)) / (1 + x**2)


# 2. Generate the same 15 sample points as Question 1
np.random.seed(42)
x = np.sort(np.random.uniform(-6, 12, 15))
y = g(x)

# 3. Add zero-mean Gaussian noise with variance 0.25
# Standard deviation = sqrt(0.25) = 0.5
noise = np.random.normal(0, 0.5, 15)
y_noisy = y + noise

# Scale input to approximately [-1, 1]
x_scaled = (x - 3) / 9

X = x_scaled.reshape(-1, 1)
Y = y_noisy.reshape(-1, 1)


# 4. Neural network with one hidden layer
class NeuralNetwork:

    def __init__(self, hidden_neurons, learning_rate):
        self.learning_rate = learning_rate

        # Weights and biases initialized uniformly in [-0.2, +0.2]
        self.W1 = np.random.uniform(
            -0.2, 0.2, (1, hidden_neurons)
        )
        self.b1 = np.random.uniform(
            -0.2, 0.2, (1, hidden_neurons)
        )
        self.W2 = np.random.uniform(
            -0.2, 0.2, (hidden_neurons, 1)
        )
        self.b2 = np.random.uniform(
            -0.2, 0.2, (1, 1)
        )

    # 5. Forward propagation
    def forward(self, X):
        self.z1 = np.dot(X, self.W1) + self.b1

        # Hidden layer: tanh activation with slope 1
        self.a1 = np.tanh(self.z1)

        # Output layer: linear activation
        self.output = np.dot(self.a1, self.W2) + self.b2

        return self.output

    # 6. Backpropagation training
    def train(self, X, Y, max_epochs=100000):
        previous_sse = float("inf")

        for epoch in range(max_epochs):

            # Forward pass
            prediction = self.forward(X)

            # Error and sum of squared errors
            error = prediction - Y
            sse = np.sum(error ** 2)

            n = len(X)

            # Gradient at output layer for SSE/n
            delta_output = 2 * error / n

            dW2 = np.dot(self.a1.T, delta_output)
            db2 = np.sum(delta_output, axis=0, keepdims=True)

            # Backpropagate through tanh hidden layer
            delta_hidden = (
                np.dot(delta_output, self.W2.T)
                * (1 - self.a1 ** 2)
            )

            dW1 = np.dot(X.T, delta_hidden)
            db1 = np.sum(delta_hidden, axis=0, keepdims=True)

            # Update weights and biases
            self.W2 -= self.learning_rate * dW2
            self.b2 -= self.learning_rate * db2
            self.W1 -= self.learning_rate * dW1
            self.b1 -= self.learning_rate * db1

            # Stop when change in SSE is very small
            if epoch > 100 and abs(previous_sse - sse) < 1e-10:
                break

            previous_sse = sse

        return epoch + 1, sse

    # 7. Prediction
    def predict(self, X):
        return self.forward(X)


# 8. Train all four required configurations
network_configurations = [
    (3, 0.05),
    (3, 0.01),
    (12, 0.05),
    (12, 0.01)
]

trained_networks = []

for neurons, learning_rate in network_configurations:
    print("\nTraining network")
    print("Hidden neurons:", neurons)
    print("Learning rate:", learning_rate)

    model = NeuralNetwork(neurons, learning_rate)
    epochs, training_sse = model.train(X, Y)

    print("Epochs:", epochs)
    print("Training SSE:", training_sse)

    trained_networks.append(
        (neurons, learning_rate, model, training_sse)
    )


# 9. Test on a dense range of x values
x_test = np.linspace(-6, 12, 500)
y_true = g(x_test)

x_test_scaled = ((x_test - 3) / 9).reshape(-1, 1)


# 10. Plot all trained networks against the original function
plt.figure(figsize=(12, 6))
plt.plot(
    x_test, y_true,
    color="black", linewidth=2,
    label="Original function"
)
plt.scatter(
    x, y_noisy,
    color="red",
    label="Noisy training samples"
)

for neurons, learning_rate, model, training_sse in trained_networks:
    prediction = model.predict(x_test_scaled).flatten()

    # Compare against the original, noise-free function
    test_sse = np.sum((y_true - prediction) ** 2)

    print(
        f"\nNetwork: {neurons} neurons, "
        f"learning rate: {learning_rate}"
    )
    print("Training SSE:", training_sse)
    print("Test SSE against original function:", test_sse)

    plt.plot(
        x_test,
        prediction,
        label=f"{neurons} neurons, LR={learning_rate}"
    )

plt.xlabel("x")
plt.ylabel("g(x)")
plt.title("MLNN Function Approximation")
plt.legend()
plt.grid(True)
plt.show()
```

## 2.3 Explanation of the program

1. **Generate data:** The same seed and random sampling method as Question 1 generate the same 15 x values.
2. **Add noise:** `np.random.normal(0, 0.5, 15)` generates 15 noise values with mean zero and standard deviation 0.5.
3. **Initialize weights:** `np.random.uniform(-0.2, 0.2, ...)` initializes weights and biases in the required range.
4. **Forward propagation:** The input is multiplied by hidden weights, bias is added, and tanh is applied. The hidden output is then passed to the linear output neuron.
5. **Calculate SSE:** The difference between predicted output and noisy target is squared and summed.
6. **Backpropagation:** Gradients are calculated for output and hidden weights. The derivative of tanh is `1 - a1**2`.
7. **Update weights:** Each weight and bias is adjusted using the learning rate.
8. **Stop condition:** Training stops when the change in SSE is smaller than the chosen tolerance, or when the maximum number of epochs is reached.
9. **Test:** The trained networks predict values on a dense x grid. Their test SSE is compared against the original noise-free function.

The stopping tolerance is a practical numerical interpretation of “the rate of change of SSE becomes significantly small.” Training may reach the maximum epoch limit if it does not meet the tolerance. The reported training SSE is measured against noisy targets, while test SSE is measured against the original function.

## 2.4 Conclusion

An MLNN can approximate nonlinear functions using hidden neurons and nonlinear activation functions. A network with 12 hidden units has greater approximation capacity than one with 3 hidden units, but more neurons do not guarantee better generalization. Learning rate affects the speed and stability of training. Noise makes the approximation more difficult because the network learns from noisy observations.

---

# Assignment II – VGG16 and VGG19

The assignment refers to the paper:

**Karen Simonyan and Andrew Zisserman, “Very Deep Convolutional Networks for Large-Scale Image Recognition,” ICLR 2015.**

Paper link: https://arxiv.org/abs/1409.1556

## Question 1 – Study the VGG16/VGG19 paper

### 1.1 What is VGG?

VGG is a Convolutional Neural Network architecture used for image recognition and classification. It was developed by the Visual Geometry Group at the University of Oxford.

Its central design idea is to use small 3 × 3 convolution filters and increase the depth of the network.

### 1.2 Difference between VGG16 and VGG19

| Feature | VGG16 | VGG19 |
|---|---:|---:|
| Convolution layers | 13 | 16 |
| Fully connected layers | 3 | 3 |
| Total weight layers | 16 | 19 |
| Convolution blocks | 5 | 5 |
| Convolution filter size | 3 × 3 | 3 × 3 |
| Max pooling size | 2 × 2 | 2 × 2 |

The numbers 16 and 19 count layers with trainable weights, not every operation in the network.

### 1.3 Task (i): Choice of filter size and number of filters at each layer

VGG uses 3 × 3 convolution filters. The number of filters increases as the network becomes deeper.

#### VGG16

| Block | Number of convolution layers | Filters in each layer |
|---|---:|---:|
| Block 1 | 2 | 64 |
| Block 2 | 2 | 128 |
| Block 3 | 3 | 256 |
| Block 4 | 3 | 512 |
| Block 5 | 3 | 512 |

#### VGG19

| Block | Number of convolution layers | Filters in each layer |
|---|---:|---:|
| Block 1 | 2 | 64 |
| Block 2 | 2 | 128 |
| Block 3 | 4 | 256 |
| Block 4 | 4 | 512 |
| Block 5 | 4 | 512 |

The number of filters is the number of output channels produced by that convolution layer.

VGG uses:
- Convolution kernel: 3 × 3.
- Convolution stride: 1.
- Padding: 1 pixel on each side, preserving spatial dimensions.
- Max pooling: 2 × 2 with stride 2.
- Hidden activation: ReLU.

**Why 3 × 3 filters?**

A 3 × 3 filter examines a small local region. Stacking multiple 3 × 3 convolution layers increases the effective receptive field:

- One 3 × 3 layer: effective receptive field 3 × 3.
- Two stacked 3 × 3 layers: 5 × 5.
- Three stacked 3 × 3 layers: 7 × 7.

Stacking small filters also introduces more nonlinear transformations than one large filter with the same effective receptive field.

### 1.4 Task (ii): Calculate parameters and hyperparameters

For a convolution layer:

\[
Parameters=(K_hK_wC_{in}+1)C_{out}
\]

Where:
- \(K_h\) = kernel height.
- \(K_w\) = kernel width.
- \(C_{in}\) = number of input channels.
- \(C_{out}\) = number of output filters.
- The `+1` accounts for one bias per output filter.

**Example 1: First VGG convolution layer**

Input image: 224 × 224 × 3  
Kernel: 3 × 3  
Output filters: 64

Parameters per filter:

\[
3\times3\times3+1=28
\]

Total parameters:

\[
28\times64=1792
\]

**Example 2: Second convolution layer**

Input channels: 64  
Kernel: 3 × 3  
Output filters: 64

\[
(3\times3\times64+1)\times64
\]

\[
=577\times64=36928
\]

**Parameters vs hyperparameters**

| Parameters | Hyperparameters |
|---|---|
| Learned during training | Chosen by model designer |
| Filter weights | Filter size |
| Bias values | Number of filters |
| Updated through backpropagation | Stride and padding |
|  | Activation function |
|  | Learning rate |

A single filter response at one spatial location is calculated by multiplying the filter weights with the corresponding input patch, summing the products, adding bias, and applying the activation function.

### 1.5 Task (iii): Effect of increasing convolution layers

- **Larger receptive field:** Deeper layers can use information from a larger region of the original image.
- **Better feature extraction:** Early layers learn edges; middle layers learn textures and shapes; deeper layers learn object parts and complex patterns.
- **More nonlinear transformations:** Additional convolution and ReLU operations allow more complex functions to be learned.
- **Higher computational cost:** More layers require more calculations, memory and training time.
- **Possible overfitting:** A more complex model can overfit when training data is insufficient.

**Conclusion:** Increasing depth can improve feature extraction, but also increases computational requirements and may increase overfitting risk.

### 1.6 Task (iv): Effect of changing activation function

VGG uses ReLU:

\[
ReLU(x)=\max(0,x)
\]

| Activation | Characteristics |
|---|---|
| ReLU | Efficient; positive values pass through; can have dead neurons |
| Sigmoid | Output from 0 to 1; can suffer from vanishing gradients |
| Tanh | Output from -1 to 1; can also suffer from vanishing gradients |
| Leaky ReLU | Allows a small negative output for negative inputs |

ReLU is computationally efficient and does not saturate for positive inputs. Changing activation can affect gradient flow, convergence speed, feature learning and final accuracy.

---

## Question 2 – Load pretrained VGG16 and analyze filters

### Tasks

1. Download a pretrained VGG16/VGG19 model trained on ImageNet.
2. Display coefficients of eight randomly selected filters from each convolution layer in a chosen stack.
3. Display the output/feature maps produced by those filters.
4. Categorize the filters as high-pass or low-pass.
5. Display their frequency responses.

This solution uses **VGG16 Block 1**, which contains `block1_conv1` and `block1_conv2`. Eight output filters are selected from each layer.

### 2.1 Important concepts

**Pretrained model:** A model whose weights have already been learned from a large dataset. `weights="imagenet"` loads VGG16 weights trained on ImageNet.

**Filter:** A small set of learned weights that scans an input image or feature map to detect patterns.

**Feature map:** The output produced by a convolution filter. It indicates where the filter's learned pattern is present.

**Low-pass filter:** Emphasizes low spatial frequencies, often associated with smooth regions and gradual changes.

**High-pass filter:** Emphasizes high spatial frequencies, often associated with edges, sharp changes and fine details.

**Frequency response:** Describes how strongly a filter responds to different spatial frequencies. It can be calculated using the 2D Fourier Transform:

\[
H(u,v)=FFT2(h(x,y))
\]

The centre of a shifted frequency spectrum represents low frequencies; areas farther from the centre represent higher frequencies.

CNN filters are learned feature detectors and are not necessarily ideal high-pass or low-pass filters. Some may be band-pass or orientation-selective. The code below uses a simple frequency-energy heuristic for categorization.

### 2.2 Install libraries

Activate the virtual environment, then run:

```bash
python -m pip install tensorflow numpy matplotlib pillow
```

The first run downloads the ImageNet VGG16 weights and the example image, so internet access is needed.

### 2.3 Complete Python program

```python
import numpy as np
import matplotlib.pyplot as plt
import tensorflow as tf

from tensorflow.keras.applications import VGG16
from tensorflow.keras.applications.vgg16 import preprocess_input
from tensorflow.keras.preprocessing import image
from tensorflow.keras.models import Model
from tensorflow.keras.utils import get_file


# 1. Load pretrained VGG16
base_model = VGG16(
    weights="imagenet",
    include_top=False
)

print("VGG16 model loaded successfully")


# 2. Download and load an example image
image_url = (
    "https://storage.googleapis.com/download.tensorflow.org/"
    "example_images/YellowLabradorLooking_new.jpg"
)

image_path = get_file("sample_image.jpg", image_url)

img = image.load_img(
    image_path,
    target_size=(224, 224)
)

img_array = image.img_to_array(img)
img_array = np.expand_dims(img_array, axis=0)

# Preprocess using the VGG16-specific preprocessing
img_array = preprocess_input(img_array)

print("Image loaded successfully")


# 3. Select the convolution layers in Block 1
layer_names = [
    "block1_conv1",
    "block1_conv2"
]

# Create a model that returns both layer outputs
intermediate_model = Model(
    inputs=base_model.input,
    outputs=[
        base_model.get_layer(name).output
        for name in layer_names
    ]
)

# Calculate feature maps
feature_maps = intermediate_model.predict(img_array)

print("Feature maps generated")


# 4. Randomly select eight output filters from each layer
np.random.seed(42)
selected_filters = {}

for layer_name in layer_names:
    layer = base_model.get_layer(layer_name)
    weights, biases = layer.get_weights()

    total_filters = weights.shape[-1]

    selected_indices = np.random.choice(
        total_filters,
        size=8,
        replace=False
    )

    selected_filters[layer_name] = selected_indices

    print("\nLayer:", layer_name)
    print("Weight tensor shape:", weights.shape)
    print("Selected filter indices:", selected_indices)


# 5. Display coefficient summaries for selected filters
for layer_name in layer_names:
    layer = base_model.get_layer(layer_name)
    weights, biases = layer.get_weights()

    selected_indices = selected_filters[layer_name]

    fig, axes = plt.subplots(2, 4, figsize=(12, 6))
    fig.suptitle("Filter Coefficients - " + layer_name)

    for i, filter_index in enumerate(selected_indices):
        # Full filter shape: (kernel height, kernel width, input channels)
        kernel = weights[:, :, :, filter_index]

        # Compact 2D summary across input channels.
        # Original full coefficients remain in `weights`.
        kernel_display = np.mean(kernel, axis=2)

        ax = axes[i // 4, i % 4]
        ax.imshow(kernel_display, cmap="coolwarm")
        ax.set_title("Filter " + str(filter_index))
        ax.axis("off")

    plt.tight_layout()
    plt.show()


# 6. Display feature maps produced by the selected filters
for layer_index, layer_name in enumerate(layer_names):
    maps = feature_maps[layer_index][0]
    selected_indices = selected_filters[layer_name]

    fig, axes = plt.subplots(2, 4, figsize=(12, 6))
    fig.suptitle("Feature Maps - " + layer_name)

    for i, filter_index in enumerate(selected_indices):
        ax = axes[i // 4, i % 4]

        ax.imshow(
            maps[:, :, filter_index],
            cmap="gray"
        )

        ax.set_title("Filter " + str(filter_index))
        ax.axis("off")

    plt.tight_layout()
    plt.show()


# 7. Calculate the 2D frequency response
def frequency_response(kernel):
    # Make a 2D summary across input channels
    kernel_2d = np.mean(kernel, axis=2)

    # Zero-pad to make the spectrum easier to view
    padded = np.zeros((64, 64))
    padded[:3, :3] = kernel_2d

    fft = np.fft.fft2(padded)
    fft_shift = np.fft.fftshift(fft)

    magnitude = np.abs(fft_shift)
    response = 20 * np.log10(magnitude + 1e-8)

    return response


# 8. Categorize filters and display frequency response
for layer_name in layer_names:
    layer = base_model.get_layer(layer_name)
    weights, biases = layer.get_weights()

    selected_indices = selected_filters[layer_name]

    fig, axes = plt.subplots(2, 4, figsize=(12, 7))
    fig.suptitle("Frequency Response - " + layer_name)

    print("\nFrequency classification:", layer_name)

    for i, filter_index in enumerate(selected_indices):
        kernel = weights[:, :, :, filter_index]
        kernel_2d = np.mean(kernel, axis=2)

        response = frequency_response(kernel)

        # Calculate spectral energy using the same 64 x 64
        # zero-padded 2D kernel.
        padded = np.zeros((64, 64))
        padded[:3, :3] = kernel_2d

        spectrum = np.fft.fftshift(np.fft.fft2(padded))
        energy = np.abs(spectrum) ** 2

        h, w = energy.shape
        yy, xx = np.ogrid[:h, :w]

        radius = np.sqrt(
            (yy - h // 2) ** 2 +
            (xx - w // 2) ** 2
        )

        # Separate low- and high-frequency regions
        low_energy = np.sum(energy[radius <= 8])
        high_energy = np.sum(energy[radius > 8])

        if low_energy > high_energy:
            category = "Low Pass"
        else:
            category = "High Pass"

        print("Filter", filter_index, ":", category)

        ax = axes[i // 4, i % 4]
        ax.imshow(response, cmap="inferno")
        ax.set_title(
            "Filter " + str(filter_index) + "\n" + category
        )
        ax.axis("off")

    plt.tight_layout()
    plt.show()


print("\nVGG16 filter analysis completed")
```

### 2.4 Explanation of the program

**Step 1 – Load VGG16**

```python
base_model = VGG16(weights="imagenet", include_top=False)
```

This loads VGG16 with pretrained ImageNet weights. `include_top=False` removes the final classification layers and retains the convolutional feature extractor.

**Step 2 – Load image**

```python
img = image.load_img(image_path, target_size=(224, 224))
```

The image is resized to 224 × 224. `preprocess_input()` applies the input preprocessing expected by VGG16.

**Step 3 – Select layers**

```python
layer_names = ["block1_conv1", "block1_conv2"]
```

Block 1 has two convolution layers. The second convolution receives the first convolution layer's output as its input.

**Step 4 – Extract weights**

```python
weights, biases = layer.get_weights()
```

A convolution weight tensor has shape:

\[
(K_h,K_w,C_{in},C_{out})
\]

For `block1_conv1`, the shape is `(3, 3, 3, 64)`. For `block1_conv2`, it is `(3, 3, 64, 64)`.

**Step 5 – Select eight filters**

```python
np.random.choice(total_filters, size=8, replace=False)
```

This chooses eight distinct output filters from each selected layer.

**Step 6 – Display coefficients**

```python
kernel = weights[:, :, :, filter_index]
```

This extracts all coefficients for one output filter. The program averages across input channels only to create a compact 3 × 3 visualization. The original coefficient tensor is not modified.

**Step 7 – Display feature maps**

```python
maps[:, :, filter_index]
```

This selects the spatial output produced by one filter. These maps are the outputs of the corresponding convolution layers, so the second layer receives the preceding layer's output.

**Step 8 – Frequency response**

`np.fft.fft2()` calculates the two-dimensional Fourier Transform. `np.fft.fftshift()` moves the zero-frequency component to the centre. The logarithmic magnitude is plotted.

**Step 9 – High-pass/low-pass heuristic**

The code compares spectral energy near the centre with energy farther away:

- More energy in the selected low-frequency region: labelled Low Pass.
- More energy in the remaining high-frequency region: labelled High Pass.

This is a simplified heuristic, not a definitive physical classification of every CNN filter.

### 2.5 Expected output

The program produces:

1. Eight coefficient visualizations for `block1_conv1`.
2. Eight coefficient visualizations for `block1_conv2`.
3. Eight feature maps for each layer.
4. Frequency response plots for the selected filters.
5. A printed high-pass/low-pass label for each selected filter.

Exact selected indices and classifications depend on the model weights and frequency-energy calculation.

---

# Quick revision

## Assignment I

| Topic | Remember |
|---|---|
| Given function | `g(x) = ((x-2)*(2*x+1))/(1+x**2)` |
| Range | -6 to 12 |
| Sample points | 15 |
| Polynomial approximation | Degrees 1 to 14 in this solution |
| Error | Actual - Predicted |
| SSE | Sum of squared errors |
| Neural network A | 1 hidden layer, 3 units |
| Neural network B | 1 hidden layer, 12 units |
| Hidden activation | tanh |
| Output activation | Linear |
| Noise variance | 0.25 |
| Noise standard deviation | 0.5 |
| Learning rates | 0.05 and 0.01 |
| Weight initialization | Uniform [-0.2, +0.2] |
| Training | Backpropagation |

## Assignment II

| Topic | Remember |
|---|---|
| VGG16 | 13 convolution + 3 fully connected weight layers |
| VGG19 | 16 convolution + 3 fully connected weight layers |
| Convolution filter | 3 × 3 |
| Convolution stride | 1 |
| Convolution padding | 1 |
| Max pooling | 2 × 2, stride 2 |
| Activation | ReLU |
| Filter parameters | Kernel weights plus bias |
| Feature map | Output of a filter |
| Low-pass | Emphasizes lower spatial frequencies |
| High-pass | Emphasizes higher spatial frequencies |
| Frequency response | Magnitude of 2D Fourier Transform |

## Final practical checklist

- [ ] Create and activate a Python virtual environment.
- [ ] Install NumPy and Matplotlib.
- [ ] Run the polynomial approximation program.
- [ ] Understand pointwise error and SSE.
- [ ] Run all four neural network configurations.
- [ ] Understand forward propagation and backpropagation.
- [ ] Install TensorFlow and Pillow.
- [ ] Download the pretrained VGG16 weights.
- [ ] Run the VGG filter analysis program.
- [ ] Understand filter coefficients, feature maps and frequency response.
- [ ] Be ready to explain why a filter may be called high-pass or low-pass.

**Important:** Numerical SSE values, neural network convergence, filter selections and frequency classifications should be taken from your actual program execution. They are not fixed answers and may vary with initialization, software version and training behaviour.
