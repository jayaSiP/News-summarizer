# 📰 Newsly – AI News Summarizer

An AI-powered news summarization application that retrieves relevant web search results and transforms them into concise, easy-to-understand summaries using Large Language Models (LLMs).

Newsly combines **LangChain, Groq, and Tavily Search API** to simplify news research and help users quickly understand current topics without going through multiple articles.

## 🚀 Live Demo

🔗 **[Try Newsly](https://newsly-aii.streamlit.app/)**

## ✨ Features

- **News Search:** Search for news and information across different topics.
- **Web Search Integration:** Retrieve relevant and recent web results using Tavily.
- **AI-Powered Summarization:** Generate concise and structured summaries using Groq LLMs.
- **Source References:** Access original sources through clickable links.
- **Interactive Interface:** Simple and user-friendly interface built with Streamlit.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Streamlit | Interactive web interface |
| LangChain | LLM workflow orchestration |
| Groq | LLM inference |
| Tavily Search API | Web search and information retrieval |
| Python-dotenv | Environment variable management |

## ⚙️ How It Works

1. The user enters a topic or news query.
2. Tavily Search retrieves relevant web results.
3. LangChain manages the interaction between the search tool and the language model.
4. Groq LLM processes the retrieved information and generates a concise summary.
5. The application displays the summary along with links to the original sources.

## 📂 Project Structure

```text
News-Summarizer/
│
├── app.py
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

## 💻 Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/jayaSiP/News-summarizer.git
cd News-summarizer
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure API keys

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```

Obtain API keys from:

- [Groq Console](https://console.groq.com/)
- [Tavily](https://tavily.com/)

### 5. Run the application

```bash
streamlit run app.py
```

The application will open in your browser.

## 🔮 Future Improvements

- Add category-based news filtering.
- Support multiple languages for summaries.
- Introduce personalized news recommendations.
- Improve summarization with source comparison and fact-checking capabilities.

## 👩‍💻 Author

**Jaya Singh**

Full Stack Developer | AI & Generative AI Enthusiast

- 🐙 GitHub: [jayaSiP](https://github.com/jayaSiP)


---

⭐ If you find this project useful, consider giving it a star!
