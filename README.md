# ✨ GlowGuide AI – Multi-Model Beauty & Fashion Assistant

**GlowGuide AI** is an AI-powered beauty and fashion assistant that helps users discover suitable beauty, skincare, haircare, and fashion products based on their needs, preferences, and budget.

The application combines Machine Learning, Deep Learning, Natural Language Processing, and Generative AI to provide an interactive shopping assistance experience through a simple web interface.

## 🌟 Key Features

### 1. 🤖 AI Chatbot & Product Recommendation
- Understands user queries using Natural Language Processing.
- Predicts product categories using TF-IDF and Logistic Regression.
- Recommends the top 3 matching products using Cosine Similarity.
- Filters products according to the user's selected budget.
- Provides daily beauty tips and helpful responses.

### 2. 🖼️ AI Image Classification
- Upload an image for AI-powered classification.
- Uses a pretrained Vision Transformer (ViT) model.
- Displays the top 3 predicted labels with confidence scores.

### 3. ✍️ AI Text Completion
- Generates fashion-related text from user prompts.
- Uses the pretrained DistilGPT-2 language model.
- Helps users explore fashion ideas and descriptions.

### 4. 🎨 AI Image Generation
- Generates fashion-related images from text descriptions.
- Uses the SD-Turbo text-to-image generation model.
- Requires GPU support for image generation.

### 5. 📊 Product Dataset & Analytics
- Displays the complete product catalogue.
- Shows product categories and pricing information.
- Provides visual category distribution using charts.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Gradio | Interactive web interface |
| Scikit-learn | Machine Learning |
| TF-IDF | Text feature extraction |
| Logistic Regression | Intent classification |
| Cosine Similarity | Product recommendation |
| Vision Transformer (ViT) | Image classification |
| DistilGPT-2 | Text generation |
| SD-Turbo | AI image generation |
| Pandas & NumPy | Data processing |
| Matplotlib | Data visualization |
| Hugging Face | Pretrained AI models |
| Google Colab | Development environment |

## 🧠 How It Works

1. The user enters a product-related query.
2. The system cleans and preprocesses the text.
3. Logistic Regression predicts the product category using TF-IDF features.
4. Cosine Similarity identifies relevant products.
5. The budget filter removes products exceeding the selected price.
6. The chatbot displays up to three recommended products.

Other AI functionalities operate independently through separate application tabs.

## 📂 Application Modules

The application contains five interactive modules:

- AI Chatbot
- Image Classification
- AI Text Completion
- AI Image Generation
- Product Dataset & Analytics

## 📊 Machine Learning Evaluation

The intent classifier was evaluated using 20 unseen test queries.

| Evaluation | Accuracy |
|---|---:|
| Training Accuracy | 100% |
| Leave-One-Out Cross-Validation | 0% |
| Unseen Test Accuracy | 70% |

**Product Recommendation Performance:** The top-ranked product belonged to the correct category for 14 out of 20 unseen test queries.

The evaluation highlights the importance of having a larger and more diverse training dataset.

## 🚀 Installation & Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/GlowGuide-AI.git
```

### Step 2: Navigate to the Project

```bash
cd GlowGuide-AI
```

### Step 3: Install Dependencies

```bash
pip install gradio pandas numpy scikit-learn matplotlib transformers diffusers torch
```

### Step 4: Run the Application

Open the project notebook in **Google Colab** and execute the cells in order.

For AI Image Generation, enable a GPU runtime (T4 GPU recommended).

The Gradio interface generates a temporary public link to access the application.

## ⚙️ System Requirements

- Python 3
- Google Colab
- Internet connection for pretrained model downloads
- CPU for chatbot, classification, and text completion
- GPU for AI image generation

## 🔮 Future Enhancements

- Expand the product catalogue with real-world product data.
- Improve intent classification using a larger training dataset.
- Implement sentence embeddings for semantic product recommendations.
- Add fashion-specific image classification.
- Introduce personalized recommendations based on user preferences.
- Deploy the application on a permanent cloud server.

## 👩‍💻 Developer

**Maitri Adroja**

B.Tech – Computer Engineering  
Marwadi University, Rajkot, Gujarat, India

## 📌 Project Information

- **Project Name:** GlowGuide AI
- **Domain:** Artificial Intelligence & Machine Learning
- **Project Type:** AI-Powered Web Application
- **Interface:** Gradio
- **Development Platform:** Google Colab

---

⭐ If you find this project interesting, consider giving it a star!
