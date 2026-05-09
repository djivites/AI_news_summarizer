# Agentic AI Chatbots & AI News Summarizer

This repository contains an end-to-end Agentic AI application built using **LangGraph**, **LangChain**, and **Streamlit**. It provides multiple AI use cases, ranging from a standard chatbot to an advanced web-aware assistant and an automated AI News Summarizer.

## Features & Use Cases

- **Basic Chatbot**: A simple, conversational AI powered by Groq LLMs.
- **Chatbot With Web**: An agentic chatbot with internet search capabilities using the Tavily API, allowing it to fetch up-to-date information to answer user queries.
- **AI News Explorer**: A specialized agentic workflow that automatically fetches, summarizes, and displays the latest news in the AI space based on your preferred timeframe (Daily, Weekly, Monthly).

## Technology Stack

- **Frontend**: Streamlit
- **Agent Framework**: LangGraph & LangChain
- **LLM Provider**: Groq
- **Web Search**: Tavily Search API

## Setup Instructions

1. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
2. **Run the application**:
   ```bash
   streamlit run app.py
   ```

## Configuration & Usage

Once you run the application, the Streamlit UI will open in your browser. From the sidebar, you can:
1. Select your preferred LLM provider (e.g., Groq) and model.
2. Enter your **Groq API Key** and **Tavily API Key** securely within the UI.
3. Choose your desired use case: Basic Chatbot, Chatbot With Web, or AI News.
4. If using AI News, select your timeframe (Daily/Weekly/Monthly) and click "Fetch Latest AI News".