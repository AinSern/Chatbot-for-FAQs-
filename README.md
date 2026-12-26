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

<img width="1891" height="768" alt="Screenshot 2026-12-26 190603" src="https://github.com/user-attachments/assets/fb6a1562-31c7-43d5-84c0-474e424d8544" />


<img width="62" height="2" alt="Screenshot 2026-12-26 190734" src="https://github.com/user-attachments/assets/65ae4887-3b1d-4bd5-889f-f1e67c353e0e" />
<img width="1887" height="775" alt="Screenshot 2026-12-26 190855" src="https://github.com/user-attachments/assets/01314342-531e-48df-9dec-73fce43bd6e8" />
<img width="1901" height="772" alt="Screenshot 2026-12-26 190836" src="https://github.com/user-attachments/assets/8b451991-9df7-47a6-9beb-2804878023dc" />
<img width="1868" height="762" alt="Screenshot 2026-12-26 190743" src="https://github.com/user-attachments/assets/6b98edce-e63e-437a-914b-e4e43ab9bdf1" />

## How It Works

1. **Collect:** FAQs are loaded from the CSV file.
2. **Preprocess:** Each question is lowercased, cleaned, tokenized, stripped of stopwords and lemmatized.
3. **Vectorize:** The cleaned FAQ questions are converted into TF-IDF vectors.
4. **Match:** The user's question goes through the same preprocessing and vectorizing. Cosine similarity is computed against every FAQ.
5. **Respond:** The answer to the highest-scoring FAQ is returned. If the score is below the threshold (for example 0.3), the bot says it didn't understand.

## Example Code

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

def get_answer(user_q, vectorizer, faq_vectors, answers, threshold=0.3):
    q_vec = vectorizer.transform([preprocess(user_q)])
    scores = cosine_similarity(q_vec, faq_vectors)[0]
    best = scores.argmax()
    if scores[best] < threshold:
        return "Sorry, I couldn't find an answer. Please rephrase your question."
    return answers[best]


