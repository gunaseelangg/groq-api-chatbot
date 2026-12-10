# 🤖 Groq API Chatbot – Google Colab

## 📌 Project Description

This project is an AI-powered chatbot developed using Python and the Groq API in Google Colab. It uses the `openai/gpt-oss-20b` language model to generate intelligent, real-time responses to user questions.

## 🚀 Features

- AI-powered chatbot.
- Groq API integration.
- GPT-OSS 20B language model.
- Interactive conversation.
- Maintains conversation history.
- Secure API key input using `getpass`.
- Runs directly in Google Colab without local installation.

## 🛠️ Technologies Used

- Python
- Google Colab
- Groq API
- Groq Python SDK
- GPT-OSS 20B

## ⚙️ Requirements

- Google account
- Internet connection
- Groq API key
- Google Colab notebook

## ▶️ How to Run

### Step 1: Open Google Colab

https://colab.research.google.com/

### Step 2: Install Groq SDK

```python
!pip install -q -U groq
```

### Step 3: Import Required Libraries

```python
from groq import Groq
from getpass import getpass
```

### Step 4: Enter Groq API Key

```python
api_key = getpass("Enter Groq API Key: ")
client = Groq(api_key=api_key)
```

Get your API key from:

https://console.groq.com/

### Step 5: Run the Chatbot

Execute the remaining notebook cells to start chatting with the AI model.

## 💡 Working Process

1. Open the chatbot notebook in Google Colab.
2. Install the required Groq library.
3. Enter the Groq API key securely.
4. Initialize the Groq client.
5. Select the language model.
6. Enter questions and receive AI-generated responses.

## 🔐 Security

- API keys are entered securely using `getpass`.
- Never share your API key publicly.
- Never upload API keys to GitHub.
- Avoid storing API keys directly in notebook code.

## 🔮 Future Enhancements

- Voice-based chatbot.
- Multilingual support.
- Chat history storage.
- Web-based chatbot interface.
- Integration with external knowledge sources.

## 👨‍💻 Author

**Your Name**

## 📄 License

This project is created for educational purposes.
