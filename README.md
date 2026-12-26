# Chatbot-for-FAQs-
An NLP-based FAQ Chatbot built using Python, NLTK, TF-IDF, and Cosine Similarity. It understands user questions, identifies the most relevant FAQ, and provides automated responses through an interactive Gradio interface.
# FAQ Chatbot

A simple NLP-based chatbot that answers user questions by finding the most similar question in a collection of FAQs. It preprocesses text with NLTK, converts it to TF-IDF vectors, and uses cosine similarity to pick the best answer.

## Features

- Custom FAQ dataset (questions and answers) for any topic or product
- Text preprocessing: lowercasing, punctuation removal, tokenization, stopword removal and lemmatization
- Question matching with TF-IDF and cosine similarity
- Confidence threshold with a fallback reply when no FAQ matches well
- Optional chat interface built with Streamlit

## Tech Stack

- Python 3.9+
- NLTK (text preprocessing)
- scikit-learn (TF-IDF, cosine similarity)
- pandas (loading the FAQ data)
- Streamlit (chat UI, optional)

## Project Structure
faq-chatbot/
├── data/
│ └── faqs.csv # columns: question, answer
├── preprocess.py # text cleaning and tokenization
├── chatbot.py # matching logic
├── app.py # Streamlit chat UI
├── requirements.txt
└── README.md

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/faq-chatbot.git
   cd faq-chatbot
   ```
2. Create a virtual environment (optional):
   ```bash
   python -m venv venv
   source venv/bin/activate    # Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Download the NLTK data:
   ```python
   import nltk
   nltk.download("punkt")
   nltk.download("stopwords")
   nltk.download("wordnet")
   ```

`requirements.txt`:nltk
scikit-learn
pandas
streamlit
## FAQ Data Format

Add your questions and answers to `data/faqs.csv`:

```csv
question,answer
How can I reset my password?,Click "Forgot password" on the login page and follow the email instructions.
What are your support hours?,Our support team is available Monday to Friday, 9 AM to 6 PM.
```

## Usage

Run the chatbot in the terminal:
```bash
python chatbot.py
```

Or launch the chat UI:
```bash
streamlit run app.py
```<img width="1600" height="649" alt="image" src="https://github.com/user-attachments/assets/d9d07e93-5353-4f44-b105-b2c322f7ad55" />

<img width="1600" height="668" alt="image" src="https://github.com/user-attachments/assets/37b3c913-ab01-4088-8db4-24528a45caf3" />
<img width="1600" height="657" alt="image" src="https://github.com/user-attachments/assets/04f0ba53-5ced-4541-88b5-24efdc7bc741" />

<img width="1600" height="652" alt="image" src="https://github.com/user-attachments/assets/2c82db0d-8074-4deb-87e1-2ddad499e4be" />
<img width="1600" height="649" alt="image" src="https://github.com/user-attachments/assets/48a52de7-ceb9-4f09-9671-4003645bed4f" />





