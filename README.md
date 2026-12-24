# GlowGuide-AI
A Multi-Model Beauty and Fashion Assistant Using Machine Learning and Generative AI
GlowGuide AI -- AI-Powered Beauty & Fashion Assistant
Author: Maitri Adroja
Department: Computer Engineering, Marwadi University, Rajkot, India
GlowGuide AI is a Python-based, web application prototype that combines machine learning and pretrained deep-learning models to assist users with beauty and fashion product discovery. It provides a chatbot for product recommendations, image classification, text completion, text-to-image generation, and a product catalogue viewer through a Gradio interface.
Features
AI Chatbot and Product Recommendations
Classifies a free-text request into a product category using TF-IDF features and Logistic Regression.
Recommends up to three products using cosine similarity.
Filters recommendations by the selected category and user-defined budget.
Includes simple fixed responses for greetings, beauty tips, and help requests.
Image Classification
Accepts an uploaded image.
Uses a pretrained Vision Transformer (ViT) model to display the top three predicted labels and confidence values.
AI Text Completion
Uses DistilGPT-2 to continue a user-provided text prompt.
AI Image Generation
Uses SD-Turbo to generate an image from a text description.
Requires a GPU runtime; the research-paper implementation reports a T4 GPU requirement for this feature.
Product Dataset
Displays a catalogue of 16 sample products across Skincare, Makeup, Fashion, and Haircare.
Includes a category distribution chart.
Technology Stack
Area                                Technologies
Programming language                Python 3
Interface                           Gradio
Classical machine learning          Scikit-learn: TF-IDF, Logistic Regression, cosine similarity
Deep learning / models              PyTorch, Hugging Face Transformers, Diffusers
Pretrained models                   google/vit-base-patch16-224, distilgpt2, stabilityai/sd-turbo
Data processing                     Pandas, NumPy
Visualisation                       Matplotlib
Development environment             Google Colab / Jupyter Notebook
System Workflow
The user enters a request and optionally selects a product category and budget.
The application cleans the text.
Greeting, tip, and help requests are handled by simple rules.
Other requests are classified using TF-IDF and Logistic Regression.
Product descriptions are represented using TF-IDF.
Cosine similarity ranks products; category and budget filters are applied.
Up to three matching products are returned.
The other tabs provide image classification, text completion, image generation, and catalogue visualisation.
Dataset
The prototype uses a sample catalogue of 16 products:
Category      Number of products
Skincare                       5 Makeup                         5 Fashion                        4 Haircare                       2 Total                 16
The product catalogue and training queries are small prototype datasets, not a live commercial product database.
Evaluation Results
The research-paper evaluation reports:
Unseen-query intent-classification accuracy: 70% (14 out of 20 test queries).
Training-query accuracy: 100% on the 15 training queries.
Leave-one-out cross-validation accuracy: 0% on the 15 training queries.
Recommendation evaluation: the top-ranked product belonged to the correct category for 14 of 20 test queries.
These results should be interpreted in light of the small training and test sets. The paper identifies limited training data and vocabulary coverage as major causes of classification errors.
Repository Structure
A suggested layout for this GitHub repository:
GlowGuide-AI/
├── Notebook/
│   └── GlowGuide_AI.ipynb
├── Research-Paper/
│   └── GlowGuide_AI_Research_Paper.pdf
├── README.md
└── requirements.txt
Adjust the filenames in this structure if your uploaded files use different names.
How to Run
The project was developed in a Google Colab notebook. To run it:
Upload or open GlowGuide_AI.ipynb in Google Colab.
Run the notebook cells in order, beginning with library installation and imports.
Allow the notebook to load the catalogue, train the intent classifier, initialise the recommender, and load the required pretrained models.
Launch the Gradio interface from the notebook.
For the AI Image Generation tab, select a GPU runtime (the paper specifies a T4 GPU requirement). Other reported features were tested on CPU.
The exact package versions and setup commands should be taken from the notebook's installation cells if they are specified there.
Limitations
The catalogue contains only 16 sample products.
The intent classifier is trained on only 15 short labelled queries.
The 20-query test set is small, so the reported 70% accuracy is an estimate.
TF-IDF similarity does not understand synonyms or semantic meaning well.
ViT uses general ImageNet classes rather than a beauty- or fashion-specific label set.
DistilGPT-2 may generate irrelevant or repetitive text.
Image generation requires a GPU.
The Gradio public sharing link is temporary while the notebook session is running.
The prototype does not maintain user profiles or personalised recommendation history.
Future Improvements
Expand the catalogue with real product data and images.
Increase and diversify labelled training queries and use stronger train/test evaluation.
Explore sentence embeddings for semantic product retrieval.
Add a fashion-specific image classifier.
Use image classification results to support product recommendations.
Add user feedback and history for personalisation.
Deploy the application on a permanent cloud service.
Research Paper
The repository includes the research paper:
"GlowGuide AI: A Multi-Model Beauty and Fashion Assistant Using Machine Learning and Generative AI."
See the Research-Paper/ folder for the PDF.
Author
Maitri Adroja
Department of Computer Engineering
Marwadi University, Rajkot, India
