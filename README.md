# Blog Generation with Translation

An intelligent blog generation system powered by LangGraph and Groq LLM that creates high-quality blog content with multi-language translation capabilities.

## 🚀 Features

- **AI-Powered Blog Generation**: Creates SEO-friendly titles and detailed content using Groq's Llama-3.1-8b-instant model
- **Multi-Language Translation**: Supports translation to Hindi and French with cultural adaptation
- **Workflow Orchestration**: Uses LangGraph for complex, stateful workflow management
- **RESTful API**: FastAPI-based REST API for easy integration
- **Structured Output**: Pydantic models ensure consistent data structures
- **LangSmith Integration**: Built-in observability and monitoring

## 🏗️ Architecture Overview

The system follows a modular, graph-based architecture:

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   FastAPI App   │───▶│   GraphBuilder   │───▶│   Blog Nodes    │
│   (app.py)      │    │                  │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │                        │
                                ▼                        ▼
                       ┌──────────────────┐    ┌─────────────────┐
                       │   LangGraph      │    │   Groq LLM      │
                       │   Workflows      │    │   Integration   │
                       └──────────────────┘    └─────────────────┘
```

### Core Components

#### 1. **FastAPI Application** (`app.py`)
- **Endpoint**: `POST /blogs`
- **Input**: JSON with `topic` and optional `language`
- **Workflow Selection**: 
  - Topic-only: Basic blog generation
  - Topic + Language: Blog generation with translation
- **Environment**: Configures LangSmith API integration

#### 2. **Graph Builder** (`src/graphs/graph_builder.py`)
Orchestrates two distinct workflows:

**Topic-Only Workflow:**
```
START → title_creation → content_generation → END
```

**Language Translation Workflow:**
```
START → title_creation → content_generation → route → [hindi_translation|french_translation] → END
```

#### 3. **Blog Node** (`src/nodes/blog_node.py`)
Core processing unit with specialized methods:

- **`title_creation()`**: Generates SEO-friendly, creative blog titles
- **`content_generation()`**: Creates detailed, markdown-formatted blog content
- **`translation()`**: Translates content with cultural adaptation using structured output
- **`route()` & `route_decision()`**: Intelligent routing for language-specific translation

#### 4. **State Management** (`src/states/blogstate.py`)
Type-safe state management using:
- **`BlogState`**: TypedDict for workflow state
- **`Blog`**: Pydantic model for structured blog data
- **Fields**: `topic`, `blog`, `current_language`

#### 5. **LLM Integration** (`src/llms/groqllm.py`)
- **Model**: Llama-3.1-8b-instant via Groq API
- **Configuration**: Environment-based API key management
- **Error Handling**: Comprehensive exception handling

## 🛠️ Installation & Setup

### Prerequisites
- Python 3.13+
- Groq API Key
- LangChain API Key (for LangSmith)

### 1. Clone Repository
```bash
git clone <repository-url>
cd bloggeneration_with_translation
```

### 2. Environment Setup
```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
# OR using uv
uv sync
```

### 3. Environment Variables
Create a `.env` file:
```env
GROQ_API_KEY=your_groq_api_key_here
LANGCHAIN_API_KEY=your_langchain_api_key_here
```

### 4. Run Application
```bash
python app.py
```
Server starts at: `http://localhost:8001`

## 📖 API Usage

### Generate Blog (Topic Only)
```bash
curl -X POST http://localhost:8001/blogs \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "Artificial Intelligence"
  }'
```

### Generate Blog with Translation
```bash
curl -X POST http://localhost:8001/blogs \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "Machine Learning",
    "language": "french"
  }'
```

### Response Format
```json
{
  "data": {
    "topic": "Artificial Intelligence",
    "blog": {
      "title": "The Future of Artificial Intelligence: Transforming Industries",
      "content": "# Introduction\n\nArtificial Intelligence (AI) has emerged..."
    },
    "current_language": "french"
  }
}
```

## 🔧 Development

### Project Structure
```
bloggeneration_with_translation/
├── app.py                 # FastAPI application entry point
├── main.py               # Alternative entry point
├── requirements.txt      # Python dependencies
├── pyproject.toml       # Project configuration
├── langgraph.json       # LangGraph configuration
├── .env                 # Environment variables
└── src/
    ├── __init__.py
    ├── graphs/
    │   ├── __init__.py
    │   └── graph_builder.py    # Workflow orchestration
    ├── llms/
    │   ├── __init__.py
    │   └── groqllm.py         # LLM integration
    ├── nodes/
    │   ├── __init__.py
    │   └── blog_node.py       # Core processing logic
    └── states/
        ├── __init__.py
        └── blogstate.py       # State management
```

### Key Dependencies
- **LangChain**: LLM framework and integrations
- **LangGraph**: Workflow orchestration
- **FastAPI**: Web framework
- **Pydantic**: Data validation
- **Groq**: LLM API integration
- **Uvicorn**: ASGI server

### LangGraph Studio Integration
The project includes LangGraph Studio configuration:
- **Graph Definition**: `./src/graphs/graph_builder.py:graph`
- **Dependencies**: Local project directory
- **Environment**: `./.env` file

## 🌐 Supported Languages

Currently supports translation to:
- **Hindi**: Cultural adaptation for Indian context
- **French**: European French with cultural references

*Note: Easy to extend for additional languages by modifying the routing logic in `blog_node.py`*

## 🔍 Monitoring & Observability

- **LangSmith Integration**: Automatic tracing and monitoring
- **Structured Logging**: Console output for debugging
- **Error Handling**: Comprehensive exception management
- **State Tracking**: Full workflow state visibility

## 🚦 Error Handling

The system includes robust error handling:
- **API Key Validation**: Checks for required environment variables
- **LLM Response Validation**: Structured output validation
- **Workflow State Management**: Type-safe state transitions
- **HTTP Error Responses**: Proper REST API error handling

## 🔮 Future Enhancements

- [ ] Additional language support (Spanish, German, etc.)
- [ ] Custom blog templates and styles
- [ ] Image generation integration
- [ ] SEO optimization features
- [ ] Batch processing capabilities
- [ ] User authentication and rate limiting
- [ ] Database integration for blog storage
- [ ] Advanced content customization options

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 🆘 Support

For issues and questions:
1. Check the existing issues
2. Create a new issue with detailed description
3. Include error logs and environment details

---

**Built with ❤️ using LangGraph, FastAPI, and Groq LLM**

## Output 

![Alt text](images/1.png)