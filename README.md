#  Customer Support Chatbot (LangChain + Groq + Gradio)

This project is a simple **AI-powered customer support chatbot** built with:
- [LangChain](https://www.langchain.com/) for prompt management and orchestration
- [Groq API](https://groq.com/) for fast and efficient LLM inference
- [Gradio](https://gradio.app/) for building a lightweight, interactive web interface

The chatbot automatically:
- Classifies queries into **categories** (Billing, Technical Support, General Inquiry)
- Detects **sentiment** (Positive, Neutral, Negative)
- Responds with an AI-generated message labeled with category + sentiment

---

##  Features

- **Automatic Categorization**: Groups queries into support areas for faster triage.
- **Sentiment Analysis**: Identifies if the customer is happy, neutral, or frustrated.
- **Interactive UI**: Clean Gradio interface for easy testing.
- **Colab Compatible**: Works out of the box on Google Colab.

---

## 🛠️ Installation

1. Clone the repository:

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
