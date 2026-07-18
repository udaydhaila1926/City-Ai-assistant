# 🌍 City AI Assistant

An AI-powered conversational assistant built using **LangChain**, **Mistral AI**, and **Streamlit**. The assistant intelligently chooses the appropriate tool to provide **real-time weather updates** and **latest city news** through natural language conversations.


## ✨ Features

- 🤖 AI-powered conversational assistant using **Mistral AI**
- 🧠 LangChain Agent with automatic tool selection
- 🌤️ Real-time weather information using **OpenWeather API**
- 📰 Latest city news using **Tavily Search API**
- 💬 ChatGPT-style Streamlit interface
- ⚡ Fast and responsive chat experience
- 🔐 Secure API key management using `.env`
- 🛠️ Modular and extensible architecture

---

## 🛠️ Tech Stack

### AI & LLM

- LangChain
- Mistral AI

### APIs

- OpenWeather API
- Tavily Search API

### Frontend

- Streamlit

### Backend

- Python

### Libraries

- Requests
- python-dotenv
- Rich

---

## 📂 Project Structure

```
city-ai-assistant/

│── app.py                 # Streamlit UI

│── agents.py              # LangChain Agent

│── requirements.txt

│── .env.example

│── README.md

└── assets/
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/udaydhaila1926/City-Ai-assistant.git

cd City-Ai-assistant
```

---

### 2. Create Virtual Environment

#### Windows

```bash
python -m venv venv

venv\Scripts\activate
```

#### Linux / macOS

```bash
python3 -m venv venv

source venv/bin/activate
```

---

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Create a `.env` File

Create a `.env` file in the project root.

```env
MISTRAL_API_KEY=your_mistral_api_key

TAVILY_API_KEY=your_tavily_api_key

OPENWEATHER_API_KEY=your_openweather_api_key
```

---

### 5. Run the Application

```bash
streamlit run app.py
```

The application will be available at:

```
http://localhost:8501
```

---

## 💬 Example Queries

- What's the weather in Delhi?
- Weather in Mumbai
- Latest news in Bangalore
- News about Jaipur
- Is it raining in Pune?

---

## 🧠 How It Works

```
User Query
      │
      ▼
LangChain Agent
      │
      ▼
Chooses Appropriate Tool
      │
 ┌────┴─────────┐
 ▼              ▼
Weather Tool   News Tool
 │              │
 ▼              ▼
OpenWeather   Tavily
      │
      ▼
Mistral AI
      │
      ▼
Response to User
```

---

## 📌 APIs Used

### 🌤️ OpenWeather API

Provides real-time weather information.

https://openweathermap.org/api

---

### 📰 Tavily Search API

Provides AI-optimized search results for current news.

https://tavily.com/

---

## 🚀 Future Improvements

- 🌍 Multi-country weather support
- 🗺️ Tourist place recommendations
- 📍 Google Maps integration
- 🎙️ Voice-based interaction
- 📂 Chat history
- 📊 Weather visualization charts
- 🌐 Multi-language support
- 🤖 Memory-enabled conversations

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create your feature branch

```bash
git checkout -b feature/new-feature
```

3. Commit your changes

```bash
git commit -m "Add new feature"
```

4. Push to the branch

```bash
git push origin feature/new-feature
```

5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Uday Singh**

- GitHub: https://github.com/udaydhaila1926
- LinkedIn: *(Add your LinkedIn profile here)*

---

⭐ If you found this project useful, don't forget to **star the repository!**
