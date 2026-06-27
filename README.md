# LinkedIn Post Generator

A Streamlit web app that generates LinkedIn posts using **few-shot prompting** with Llama 4 via Groq. You pick a topic, length, and language — the app finds real matching posts from a curated dataset and uses them as style examples to guide the LLM.

---

## Demo

![App Screenshot](https://via.placeholder.com/800x400?text=LinkedIn+Post+Generator)

---

## How It Works

1. **Preprocess** (`preprocess.py`) — Raw LinkedIn posts are enriched using the LLM to extract metadata (line count, language, tags). Tags are then unified and normalized into a clean, consistent set.
2. **Few-Shot Retrieval** (`few_shot.py`) — When generating a post, the app filters the processed dataset to find posts that match your selected topic, length, and language. These become the style examples.
3. **Post Generation** (`post_generator.py`) — A prompt is built with your preferences + the retrieved examples, and sent to Llama 4 via Groq.
4. **UI** (`main.py`) — A simple Streamlit interface to select options and display the generated post.

---

## Features

- Generate posts in **English** or **Hinglish** (Hindi + English mix)
- Control post length: **Short** (1–5 lines), **Medium** (6–10), **Long** (11–15)
- Topic selection from a dynamic tag list extracted from real posts
- Few-shot examples automatically matched to your preferences
- Powered by **Llama 4 Scout** on Groq for fast inference

---

## Project Structure

```
├── main.py               # Streamlit UI
├── post_generator.py     # Prompt builder + LLM call
├── few_shot.py           # Loads and filters example posts
├── llm_helper.py         # Groq LLM setup
├── preprocess.py         # Raw post enrichment and tag unification
├── data/
│   ├── raw_posts.json        # Original LinkedIn posts
│   └── processed_posts.json  # Enriched posts with metadata
├── .env                  # API keys (not committed)
└── requirements.txt
```

---

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/your-username/linkedin-post-generator.git
cd linkedin-post-generator
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Add your Groq API key

Create a `.env` file in the root directory:

```
GROQ_API_KEY=your_groq_api_key_here
```

Get a free API key at [console.groq.com](https://console.groq.com).

### 4. Run the app

```bash
streamlit run main.py
```

---

## Requirements

```
streamlit
langchain
langchain-groq
langchain-core
python-dotenv
pandas
```

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| [Streamlit](https://streamlit.io) | Web UI |
| [Groq](https://groq.com) | LLM inference (fast) |
| [Llama 4 Scout](https://groq.com/news/llama-4-live-day-zero-on-groq-at-lowest-cost) | Language model |
| [LangChain](https://langchain.com) | LLM chaining and prompt templates |
| Pandas | Post filtering and data handling |

---

## Notes

- The `processed_posts.json` is pre-generated. To rebuild it from raw posts, run:
  ```bash
  python preprocess.py
  ```
- Hinglish posts use the English script (Roman characters), not Devanagari.
