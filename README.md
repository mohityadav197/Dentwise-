# DentWise 🦷

DentWise is an AI-powered assistant designed to help users with dental care tips, oral hygiene advice, and answers to dental-related questions. Built with Streamlit and LangChain, DentWise leverages advanced language models and web search tools to provide accurate, up-to-date information.

## Capabilities

- **Dental Tips & Advice:** Get expert guidance on oral hygiene, brushing techniques, flossing, and general dental care.
- **Web Search Integration:** Uses DuckDuckGo to search the web for the latest dental information and news.
- **Wikipedia & Arxiv Access:** Retrieves concise summaries from Wikipedia and research papers from Arxiv for scientific dental topics.
- **Conversational Interface:** Chat with DentWise in a user-friendly interface powered by Streamlit.
- **Real-Time Responses:** Answers your queries instantly using the latest AI models.

DentWise is your go-to assistant for maintaining a healthy smile!

## Technical Details

- **Frontend:** Built with [Streamlit](https://streamlit.io/) for interactive chat-based UI.
- **AI Model:** Uses [LangChain](https://python.langchain.com/) and [ChatGroq](https://groq.com/) (Llama3-8b-8192) for natural language understanding and generation.
- **Tools & Integrations:**
  - **DuckDuckGo Search:** For real-time web search.
  - **Wikipedia & Arxiv:** For concise summaries and scientific research.
- **Environment Variables:** Requires a `GROQ_API_KEY` for model access (set in `.env`).
- **Dependencies:**  
  - `streamlit`
  - `langchain`
  - `langchain_groq`
  - `langchain_community`
  - `python-dotenv`
  - `pydantic==1.10.13` (for compatibility)
  - `aiohttp==3.8.5` (for Python 3.9 compatibility)

### Setup Instructions

1. Clone the repository.
2. Install dependencies:
    ```
    pip install -r requirements.txt
    ```
    *(Or manually install the packages listed above)*
3. Set your `GROQ_API_KEY` in a `.env` file.
4. Run the app:
    ```
    streamlit run app.py
    ```

### Compatibility Notes

- For Python 3.9, ensure you use `pydantic==1.10.13` and `aiohttp==3.8.5` to avoid compatibility errors.
