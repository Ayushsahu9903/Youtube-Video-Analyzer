# YouTube Video Analyzer

An AI-powered YouTube Video Analyzer built using **Python, Streamlit, Agno, and Groq**. This application uses an AI agent to analyze YouTube videos and generate structured reports with video overviews, topic-wise breakdowns, timestamps, and key learning points.

## Features

- **YouTube Video Analysis:** Analyze videos using their YouTube URLs.
- **AI-Powered Insights:** Generate intelligent video content analysis using Groq LLM.
- **Video Overview:** Understand video length, type, and content structure.
- **Timestamp Generation:** Identify important sections and topic transitions.
- **Topic-wise Breakdown:** Organize video content into meaningful segments.
- **Learning Points:** Highlight important concepts and practical demonstrations.
- **Interactive Interface:** Simple and user-friendly Streamlit interface.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Frontend and web interface |
| Agno | AI Agent Framework |
| Groq | LLM inference |
| GPT-OSS-120B | Language model |
| YouTubeTools | YouTube video content retrieval |
| youtube-transcript-api | Transcript retrieval |
| python-dotenv | Environment variable management |

## Project Architecture

```text
User
  |
  v
YouTube Video URL
  |
  v
Streamlit Interface (ui.py)
  |
  v
Agno AI Agent
  |
  +----------------------+
  |                      |
  v                      v
YouTubeTools          Groq LLM
  |                      |
  v                      v
Video Content       AI Analysis
  |                      |
  +----------+-----------+
             |
             v
     Structured Video Report
             |
             v
       Streamlit UI
```

## Project Structure

```text
Youtube-Video-Analyzer/
│
├── ui.py
├── youtube_analyzer.py
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

## How It Works

1. The user enters a YouTube video URL in the Streamlit interface.
2. The application initializes the Agno AI agent.
3. The agent uses YouTubeTools to retrieve video information and content.
4. The retrieved content is processed by the Groq-powered language model.
5. The AI agent generates a structured analysis.
6. The final report is displayed in the Streamlit interface.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Ayushsahu9903/Youtube-Video-Analyzer.git
cd Youtube-Video-Analyzer
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

Get your API key from [Groq Console](https://console.groq.com/keys).

### 5. Run the Application

```bash
streamlit run ui.py
```

Open your browser at:

```text
http://localhost:8501
```

## Environment Variables

| Variable | Description |
|---|---|
| GROQ_API_KEY | API key for accessing Groq models |

**Security:** Never upload your `.env` file or expose your API keys publicly.

## Deployment

The application can be deployed using Render.

Configure the following commands:

**Build Command:**

```bash
pip install -r requirements.txt
```

**Start Command:**

```bash
streamlit run ui.py --server.address 0.0.0.0 --server.port $PORT
```

Add `GROQ_API_KEY` under Render Environment Variables.

## Future Enhancements

- Downloadable PDF analysis reports.
- Chat with YouTube videos.
- Automatic video thumbnail and metadata preview.
- Multi-language video analysis.
- Video-based question generation.
- Save and manage previous analysis reports.

## Author

**Ayush Sahu**

GitHub: [Ayushsahu9903](https://github.com/Ayushsahu9903)

Project: [YouTube Video Analyzer](https://github.com/Ayushsahu9903/Youtube-Video-Analyzer)
