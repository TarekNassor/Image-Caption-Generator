# 🖼️ Image Caption Generation

An end-to-end deep learning project for automatically generating descriptive captions for images.  
The system understands visual content and generates natural language descriptions that capture objects, context, and relationships within an image.

![System Overview](images/Screenshot-33.png)

---

## 🚀 Project Features

- Automatically generates captions for input images
- Combines computer vision and NLP techniques
- Uses pretrained models for efficient feature extraction and caption generation
- Simple and user-friendly graphical interface

---

## 🧠 Model Architecture

- **Xception (Pretrained CNN)** for image feature extraction
- **Bidirectional LSTM** for sequence modeling and caption generation
- **GloVe embeddings** for improved semantic understanding of words

---

## 🛠️ Technologies Used

- **Python**
- **TensorFlow / Keras**
- **Xception Pretrained Model**
- **Bidirectional LSTM**
- **GloVe Word Embeddings**
- **GUI Application** for user interaction

---

## 📚 Dataset

The model is trained and evaluated using the **Flickr30k image captioning dataset**, which contains images paired with multiple human-written captions.

---

## ⚙️ How It Works

1. User uploads an image through the GUI  
2. Image features are extracted using Xception  
3. Features are passed to a Bi-LSTM model  
4. A descriptive caption is generated and displayed  

---

## ▶️ Installation & Usage

```bash
pip install -r requirements.txt
python app.py
