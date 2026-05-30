<h1 align="center"> MNIST Handwritten Digit Recognition using ANN</h1>

<p align="center">
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white" alt="Keras">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
</p>

<p align="center">
  <strong>An end-to-end Machine Learning pipeline built on Google Colab to classify handwritten digits with 94% accuracy.</strong>
</p>

<hr>

<h2> Project Overview</h2>
<p>
  This project implements an <strong>Artificial Neural Network (ANN)</strong> using <code>TensorFlow</code> and <code>Keras</code> to recognize handwritten digits from the classic MNIST dataset. The project covers everything from raw data preprocessing (reshaping, scaling, encoding) to deep learning model architecture and training.
</p>

<h2> Data Preprocessing Pipeline</h2>
<p>Before feeding the data into the Neural Network, a structured preprocessing workflow was followed to ensure optimal learning:</p>

<ol>
  <li><strong>Data Splitting & Inspection:</strong> The dataset was split into training and testing sets, where individual sample images were visualized in their original <code>28x28</code> pixel dimensions.</li>
  <li><strong>Reshaping:</strong> The 2D images (28x28) were flattened into a 1D vector of <code>784</code> features to make them compatible with the input layer of the ANN.</li>
  <li><strong>Min-Max Scaling:</strong> Pixel values were normalized from the range <code>[0, 255]</code> to <code>[0, 1]</code> using Min-Max scaling to speed up gradient descent optimization.</li>
  <li><strong>One-Hot Encoding:</strong> Target labels (digits 0-9) were converted into categorical binary vectors (One-Hot Encoded) representing the 10 distinct classes.</li>
</ol>

<h2> Model Architecture & Hyperparameters</h2>
<p>
  The model is built using Keras's <code>Sequential</code> API, featuring a dense network with two optimized hidden layers and a Softmax output layer.
</p>

<h3>Configuration Details:</h3>
<ul>
  <li><strong>Input Layer:</strong> 784 nodes (Flattened 28x28 image)</li>
  <li><strong>Hidden Layer 1:</strong> 400 Neurons</li>
  <li><strong>Hidden Layer 2:</strong> 300 Neurons</li>
  <li><strong>Output Layer:</strong> 10 Neurons (representing classes 0-9 with Softmax activation)</li>
</ul>

<h3> Training Hyperparameters:</h3>
<table align="left">
  <tr>
    <th>Hyperparameter</th>
    <th>Value</th>
  </tr>
  <tr>
    <td><b>Batch Size</b></td>
    <td>200</td>
  </tr>
  <tr>
    <td><b>Epochs</b></td>
    <td>10</td>
  </tr>
  <tr>
    <td><b>Total Classes</b></td>
    <td>10</td>
  </tr>
</table>

<br><br><br><br> <hr>

<h2> Results & Performance</h2>
<p>
  Thanks to the proper data scaling and optimized network depth, the model converges rapidly within 10 epochs.
</p>

<ul>
  <li><strong>Final Test Accuracy:</strong> <font color="#4CAF50"><b>94.0%</b></font></li>
  <li><strong>Visualizations:</strong> Included Matplotlib plots tracking the loss and accuracy across training steps.</li>
</ul>

<h2>How to Run This Project</h2>
<p>Follow these simple steps to run the notebook on your local machine or cloud environment:</p>

<ol>
  <li>
    <strong>Clone the repository:</strong>
    <pre><code>git clone https://github.com/imami515/digit-recognition.git</code></pre>
  </li>
  <li>
    <strong>Open in Google Colab:</strong> Upload the <code>.ipynb</code> notebook to Google Colab.
  </li>
  <li>
    <strong>Run Notebook:</strong> Execute the cells sequentially to watch the data preprocessing, model training, and performance plots in action.
  </li>
</ol>

<hr>

<h2> Author</h2>
<p>
  Developed with passion by <strong>Hussain Imami</strong>.<br>
  Feel free to reach out for collaborations, queries, or just a chat about AI!
</p>

<p>
  <a href="https://github.com/imami515">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  </a>
</p>
