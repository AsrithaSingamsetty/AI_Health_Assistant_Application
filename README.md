# 🩺 AI Health Assistant

An AI-powered Health Assistant chatbot developed using **Python, Streamlit, and Groq API**. The application provides users with general health-related information through an interactive conversational interface powered by a Large Language Model (LLM).

The chatbot is designed to answer health-related questions, provide basic wellness information, and guide users toward appropriate professional medical care when necessary.

## 🚀 Live Demo

Try the application here:

🔗 **[AI Health Assistant – Live Application](https://aihealthassistant-123.streamlit.app/)**

## 📌 Problem Statement

Develop an AI-powered Health Assistant chatbot that provides general health-related information and responds exclusively to healthcare-related queries.

## 🎯 Project Description

The AI Health Assistant is an interactive chatbot that helps users understand general health topics, symptoms, wellness practices, and medical information.

It uses a Large Language Model integrated through the Groq API to generate conversational responses. System prompts and prompt engineering techniques are implemented to restrict the chatbot to health-related topics and encourage responsible healthcare communication.

The assistant does not provide medical diagnoses or prescribe medicines and recommends consulting healthcare professionals whenever necessary.

## ✨ Key Features

- **AI-Powered Responses:** Generates conversational responses to general health-related questions.
- **Health-Focused Assistance:** Restricts chatbot responses to healthcare and wellness-related topics.
- **Prompt Engineering:** Uses carefully designed system prompts to control chatbot behavior.
- **Conversation History:** Maintains previous messages throughout the chat session.
- **Medical Safety Guidelines:** Avoids diagnosing diseases or prescribing medicines and dosages.
- **Emergency Awareness:** Advises users to seek urgent medical attention in possible emergency situations.
- **Interactive Interface:** Provides a simple and user-friendly chat interface using Streamlit.
- **Clear Chat Option:** Allows users to reset the conversation.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive chatbot interface |
| Groq API | LLM integration and inference |
| GPT-OSS 120B | Language model |
| Prompt Engineering | Controls chatbot behavior and responses |
| Python Dotenv | Secure API key management |

## 🏗️ System Workflow

1. The user enters a health-related question through the Streamlit interface.
2. The application captures the user's input.
3. The system prompt and conversation history are prepared.
4. The conversation is sent to the Groq API.
5. The GPT-OSS 120B model generates a response.
6. The chatbot displays the generated response to the user.
7. The conversation is maintained using Streamlit session state.

## 📂 Project Structure

```text
AI-Health-Assistant/
│
├── app.py
├── .env
├── requirements.txt
├── README.md
├── .gitignore
└── venv/
```

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd AI-Health-Assistant
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

Alternatively, install the required packages:

```bash
pip install streamlit python-dotenv groq
```

### 6. Configure the Groq API Key

Create a `.env` file in the project directory and add your API key:

```env
GROQ_API_KEY=your_groq_api_key
```

Get your API key from the [Groq Console](https://console.groq.com/).

**Important:** Never upload your `.env` file or expose your API key in a public repository.

### 7. Run the Application

```bash
python -m streamlit run app.py
```

The application will automatically open in your web browser.

## 📦 Requirements

Create a `requirements.txt` file containing:

```text
streamlit
python-dotenv
groq
```

## 🔒 Security

- API keys are stored using environment variables.
- Sensitive credentials are excluded from version control.
- A `.gitignore` file should be configured to prevent accidental exposure of API keys and virtual environment files.

## 🔮 Future Enhancements

- Integration of voice-based interaction.
- Personalized wellness information.
- Health report and medical document summarization.
- Multilingual health assistance.
- Improved medical information retrieval using Retrieval-Augmented Generation (RAG).

## ⚠️ Medical Disclaimer

This application is developed for educational and informational purposes only. It does not provide medical diagnoses, prescribe treatments, or replace professional medical advice. Users should consult qualified healthcare professionals for medical concerns. In emergencies, seek immediate medical attention.

## 👩‍💻 Author

**Asritha Singamsetty**

- GitHub: [AsrithaSingamsetty](https://github.com/AsrithaSingamsetty)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/asritha-singamsetty-6871b5330)

---

⭐ If you find this project useful, consider giving this repository a star!
