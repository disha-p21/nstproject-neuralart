# 🎨 NeuralArt – AdaIN Neural Style Transfer

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-red?style=for-the-badge&logo=pytorch)
![Flask](https://img.shields.io/badge/Flask-Web%20Framework-black?style=for-the-badge&logo=flask)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-purple?style=for-the-badge&logo=bootstrap)

### Transform Any Image into a Work of Art using Adaptive Instance Normalization (AdaIN)

</div>

---

## 📖 Overview

**NeuralArt** is a web-based Neural Style Transfer application that enables users to generate artistic images by combining the **content** of one image with the **style** of another.

The application is powered by **Adaptive Instance Normalization (AdaIN)**, allowing arbitrary style transfer in real time through an intuitive Flask web interface.

---

## ✨ Features

- 🖼 Upload Content Image
- 🎨 Upload Style Image
- 🎚 Adjustable Style Strength (Alpha)
- ⚡ Fast AdaIN Style Transfer
- 👀 Live Image Preview
- 📥 Download Stylized Output
- 🌌 Modern Animated User Interface
- 📱 Responsive Design
- ❓ Built-in FAQ Section
- 🖼 Example Gallery

---

## 🛠 Tech Stack

### Frontend

- HTML5
- CSS3
- Bootstrap 5
- JavaScript
- Font Awesome

### Backend

- Python
- Flask
- Jinja2

### Deep Learning

- PyTorch
- AdaIN (Adaptive Instance Normalization)

---

## 📂 Project Structure

```text
NST_Code/
│
├── app.py
├── model.py
├── templates/
│   └── index.html
│
├── static/
│   ├── uploads/
│   ├── examples/
│   └── css/
│
├── vgg_normalised.pth
├── requirements.txt
└── README.md
```
## 🖼 How to Use

1. Upload a **Content Image**
2. Upload a **Style Image**
3. Adjust the **Style Strength**
4. Click **Generate**
5. Download the stylized image

---

## 🧠 About AdaIN

Adaptive Instance Normalization (AdaIN) is a neural style transfer technique that aligns the statistical properties (mean and variance) of the content feature maps with those of the style feature maps.

Unlike optimization-based neural style transfer methods, AdaIN enables **fast arbitrary style transfer** using a single feed-forward network.

---

## 📸 Sample Workflow

```text
Content Image
       +
Style Image
       │
       ▼
 Adaptive Instance Normalization
       │
       ▼
 Stylized Image
```

---

## 💡 Future Improvements

- Multiple style blending
- High-resolution output
- Video style transfer
- Image history
- User authentication
- Cloud deployment
- GPU optimization
- Drag & Drop image upload

---

## 📚 Applications

- Digital Art
- Graphic Design
- Content Creation
- Photography
- Social Media
- AI Research
- Educational Demonstrations
---

## 🙏 Acknowledgements

- PyTorch
- Flask
- Bootstrap
- AdaIN Research Paper
- VGG-19 Pretrained Network

---

## 📄 License

This project is developed for **educational and research purposes**.

---

<div align="center">

⭐ If you found this project interesting, consider giving it a star!

</div>