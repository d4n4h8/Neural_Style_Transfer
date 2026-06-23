# 🎨 Neural Style Transfer using Deep Learning

An advanced Deep Learning project implementing **Neural Style Transfer (NST)** using PyTorch. This system blends the semantic layout of a *Content Image* with the artistic textures, colors, and brushstrokes of a *Style Image* to synthesize a completely new, visually striking piece of art.

---

### 📌 Project Overview & Objective
Neural Style Transfer highlights the power of Representation Learning within Convolutional Neural Networks (CNNs). By freezing a pre-trained **VGG19** network, the system separates and manipulates the content representation and style representation of independent images, optimizationally merging them into a single target generated image.

The objective is to analyze technical optimizations (such as altering layer configurations and tuning hyperparameter weights) to achieve stable convergence without visual artifacts.

---

### ⚙️ Core Architecture & Methodology
The pipeline extracts intermediate representations from a pre-trained **VGG19** network:
1. **Content Representation:** Captured from deeper convolutional layers (e.g., `conv4_2`), where the network encodes spatial layouts and high-level object structures rather than exact pixel values.
2. **Style Representation:** Extracted across multiple shallow and deep layers (e.g., `conv1_1`, `conv2_1`, `conv3_1`, `conv4_1`, `conv5_1`) using **Gram Matrices** to measure feature correlations and capture multi-scale textures/colors.
3. **Optimization Function:** Jointly minimizes a multi-part loss function using the **Adam Optimizer**:
   $$\mathcal{L}_{total} = \alpha \mathcal{L}_{content} + \beta \mathcal{L}_{style}$$
   *(where $\alpha$ and $\beta$ represent hyperparameter weights controlling content preservation vs. artistic stylization).*

---

### 📊 Technical Improvements & Optimization
To build upon the baseline implementation, several structural and hyperparameter configurations were benchmarked:
* **Layer Depth Tuning:** Shifting style extraction layers deeper enhanced structural harmony, preventing the style from completely obliterating content boundaries.
* **Loss Weight Ratios ($\alpha / \beta$):** Optimizing the balance ensured smooth texturing while keeping underlying objects recognizable.
* **Convergence Analysis:** Tracking loss curves over iterations to prevent pattern saturation and unnatural noise artifacts.

---

### 🛠️ Technologies Used
<p align="left">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Torchvision-000000?style=flat&logo=scikit-learn" alt="Torchvision">
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Matplotlib-11557c?style=flat" alt="Matplotlib">
</p>

---

### 🖼️ Results Showcase
Once you generate style transfer outputs, place them in your repository and display them here:

| Content Image | Style Image | Generated Masterpiece |
| :---: | :---: | :---: |
| ![Content](content.jpg) | ![Style](style.jpg) | ![Generated](generated.jpg) |

---

### 💻 How to Run Locally

1. **Clone this repository:**
   ```bash
   git clone [https://github.com/d4n4h8/Neural-Style-Transfer.git](https://github.com/d4n4h8/Neural-Style-Transfer.git)
   cd Neural-Style-Transfer
