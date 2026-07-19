
# 🤖 Multi-Agent AI System with MCP, Groq, LangGraph, PostgreSQL & FastAPI

> **Build a Full Multi-Agent AI Application from Scratch using Model Context Protocol (MCP), Groq LLM, LangGraph, PostgreSQL, and FastAPI**

## 📋 Table of Contents
- [Overview](#overview)
- [System Architecture](#system-architecture)
- [MCP Integration](#mcp-integration)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [MCP Servers Setup](#mcp-servers-setup)
- [Running the Application](#running-the-application)
- [API Documentation](#api-documentation)
- [Project Structure](#project-structure)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [Suggested Repository Names](#suggested-repository-names)

---

## 🎯 Overview

This project is a **production-ready Multi-Agent AI Travel Planner** built from scratch using:

- **MCP (Model Context Protocol)** for standardized tool integration
- **LangGraph** for agent orchestration and workflow management
- **Groq** (Llama 3.3 70B) for high-performance LLM inference
- **PostgreSQL** with pgvector for state persistence
- **FastAPI** for RESTful API exposure

**Key Learning Outcomes:**
- ✅ Build multi-agent systems from scratch
- ✅ Integrate MCP servers for tool calling
- ✅ Design LangGraph workflows
- ✅ Deploy AI applications to production

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                          FastAPI Backend                           │
│                         (app.py + backend.py)                      │
└──────────┬──────────────────────────────────────────────────────────┘
           │
┌──────────▼──────────────────────────────────────────────────────────┐
│                    LangGraph Workflow                              │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐             │
│  │   Flight    │──▶│    Hotel    │──▶│  Itinerary  │             │
│  │    Agent    │   │    Agent    │   │    Agent    │             │
│  └─────────────┘   └─────────────┘   └─────────────┘             │
│         │                  │                  │                    │
└─────────┼──────────────────┼──────────────────┼────────────────────┘
          │                  │                  │
┌─────────▼──────────────────▼──────────────────▼────────────────────┐
│                      MCP MultiServer Client                        │
│                                                                     │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐             │
│  │   Tavily    │   │ Aviation    │   │   Weather   │             │
│  │   MCP       │   │ Stack MCP   │   │   MCP       │             │
│  │   Server    │   │ Server      │   │   Server    │             │
│  └─────────────┘   └─────────────┘   └─────────────┘             │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 🔌 MCP Integration

This project uses **MCP (Model Context Protocol)** to connect multiple specialized tools:

### 1. Tavily MCP Server
- **Purpose**: Web search for hotels, attractions, and general information
- **Transport**: `streamable_http`
- **Endpoint**: `https://mcp.tavily.com/mcp/`
- **Tools Provided**: `tavily_search`

### 2. AviationStack MCP Server
- **Purpose**: Real-time flight information
- **Transport**: `stdio`
- **Command**: `uvx aviationstack-mcp`
- **Tools Provided**: Various flight-related tools

### 3. Custom Weather MCP Server
- **Purpose**: Current weather and forecasts
- **Transport**: `stdio`
- **Command**: Python script execution
- **Tools Provided**: `get_current_weather`, `get_forecast`

---

## ✨ Features

### Core Capabilities
- 🤖 **Multi-Agent Collaboration**: Specialized agents working together
- 🔧 **MCP Tool Integration**: Seamless tool calling via MCP protocol
- 🧠 **LangGraph Workflow**: Stateful, orchestrated agent execution
- ⚡ **Groq LLM**: 70B parameter model for high-quality responses
- 📦 **PostgreSQL Persistence**: State management and checkpointing
- 🌐 **FastAPI Backend**: RESTful APIs with auto-generated docs
- 🐳 **Docker Support**: Easy containerized deployment

### Agent Functions
| Agent | Task | Tools Used |
|-------|------|------------|
| **Flight Agent** | Search flights | AviationStack MCP |
| **Hotel Agent** | Find accommodations | Tavily MCP |
| **Itinerary Agent** | Create travel plan | Groq LLM |
| **Weather Agent** | Check weather | Weather MCP |

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **AI Framework** | LangGraph | Agent orchestration |
| **LLM** | Groq (Llama 3.3 70B) | Fast inference |
| **Tool Protocol** | MCP (Model Context Protocol) | Standardized tool calling |
| **MCP Servers** | Tavily, AviationStack, Weather | Data sources |
| **Backend** | FastAPI | REST API |
| **Database** | PostgreSQL + pgvector | State persistence |
| **Container** | Docker | Deployment |
| **Language** | Python 3.11+ | Core programming |

---

## 📋 Prerequisites

### Required API Keys

| Service | Purpose | Get It From |
|---------|---------|-------------|
| **Groq** | LLM Inference | [Groq Console](https://console.groq.com/keys) |
| **Tavily** | Web Search | [Tavily](https://tavily.com/) |
| **AviationStack** | Flight Data | [AviationStack](https://aviationstack.com/) |
| **OpenWeather** | Weather Data | [OpenWeather](https://openweathermap.org/api) |
| **LangSmith** | Tracing (Optional) | [LangSmith](https://smith.langchain.com/) |

### System Requirements
- Python 3.11 or higher
- PostgreSQL database
- Git
- Docker (optional)

---

## 🔧 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/rkumar49/Multi-Agent-AI-Travel-Planner-with-MCP.git
cd your-repo-name
```

### 2. Create Virtual Environment

```bash
# Windows
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# macOS/Linux
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Create Custom Weather MCP Server

Create `custom_weather_mcp_server.py`:

```python
import os
import requests
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Weather MCP Server")

@mcp.tool()
def get_current_weather(city: str):
    """Get current weather for a city"""
    api_key = os.getenv("OPENWEATHER_API_KEY")
    url = f"https://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}&units=metric"
    response = requests.get(url)
    return response.json()

@mcp.tool()
def get_forecast(city: str):
    """Get 5-day weather forecast for a city"""
    api_key = os.getenv("OPENWEATHER_API_KEY")
    url = f"https://api.openweathermap.org/data/2.5/forecast?q={city}&appid={api_key}&units=metric"
    response = requests.get(url)
    return response.json()

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

---

## ⚙️ Configuration

### Environment Variables

Create a `.env` file in the root directory:

```env
# API Keys
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
OPENWEATHER_API_KEY=your_openweather_api_key

# Database
DATABASE_URL=postgresql://username:password@host:port/database?sslmode=require

# Optional - LangSmith
LANGSMITH_TRACING=true
LANGSMITH_ENDPOINT=https://api.smith.langchain.com
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_PROJECT=TripMate-AI

# Defaults
DEFAULT_ORIGIN_IATA=FRA
```

---

## 🚀 Running the Application

### Local Development

```bash
# Start FastAPI server
uvicorn app:app --reload --host 0.0.0.0 --port 8000

# Or run directly
python app.py
```

### Access the Application
- **Frontend**: http://localhost:8000
- **API Documentation**: http://localhost:8000/docs
- **Health Check**: http://localhost:8000/health

### Docker Deployment

```bash
# Build and run
docker-compose up --build

# Stop
docker-compose down
```

---

## 📝 API Documentation

### Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Frontend interface |
| GET | `/health` | Health check |
| POST | `/chat` | Send travel query |
| GET | `/docs` | Swagger documentation |

### Example: Chat Request

```bash
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Plan a 3-day trip to Paris"}'
```

### Example Response

```json
{
  "thread_id": "user_abc123",
  "answer": "Your complete travel itinerary...",
  "flight_results": "Flight details...",
  "hotel_results": "Hotel recommendations...",
  "itinerary": "Day-by-day plan...",
  "weather_info": "Weather forecast...",
  "llm_calls": 4
}
```

---

## 📁 Project Structure

```
TripMate-AI-Using-MCP/
├── app.py                      # FastAPI application
├── backend.py                  # LangGraph workflow and agents
├── mcp_client.py               # MCP client configuration
├── custom_weather_mcp_server.py # Custom weather MCP server
├── test.py                     # Test script
├── requirements.txt            # Dependencies
├── .env                        # Environment variables
├── docker-compose.yml          # Docker orchestration
├── Dockerfile                  # Container configuration
├── static/
│   └── index.html             # Frontend interface
└── README.md                  # Documentation
```

---

## 🔄 How MCP Integration Works

### MCP Client Configuration

```python
from langchain_mcp_adapters.client import MultiServerMCPClient

client = MultiServerMCPClient({
    # HTTP-based MCP server
    "tavily": {
        "transport": "streamable_http",
        "url": f"https://mcp.tavily.com/mcp/?tavilyApiKey={TAVILY_API_KEY}"
    },
    
    # Process-based MCP server
    "weather": {
        "transport": "stdio",
        "command": r".venv\Scripts\python.exe",
        "args": ["custom_weather_mcp_server.py"],
        "env": {"OPENWEATHER_API_KEY": OPENWEATHER_API_KEY}
    }
})
```

### Tool Usage

```python
# Get all available tools
tools = await client.get_tools()

# Search with Tavily
result = await search_tool.ainvoke({"query": "hotels in Paris"})

# Get weather
weather = await weather_tool.ainvoke({"city": "Paris"})
```

---

## 🧠 How the Agents Work

### 1. Flight Agent
- Extracts destination from user query
- Calls AviationStack MCP for flight data
- Returns flight options

### 2. Hotel Agent  
- Searches for hotels using Tavily MCP
- Returns accommodation recommendations

### 3. Weather Agent
- Gets current weather and forecast
- Returns weather information for destination

### 4. Itinerary Agent
- Combines all information
- Uses Groq LLM to create day-by-day plan
- Generates practical travel advice

### 5. Final Agent
- Compiles everything
- Creates beautiful, structured response
- Includes budget estimates and tips

---

## 🌐 Deployment Options

### Deploy on Render (Free)

1. Push code to GitHub
2. Create new Web Service on Render
3. Connect repository
4. Add environment variables
5. Deploy automatically

### Deploy on Railway

1. Push code to GitHub
2. Create new project on Railway
3. Connect repository
4. Add environment variables
5. Deploy

### Deploy on AWS/GCP/Azure

1. Build Docker image
2. Push to container registry
3. Deploy to cloud platform
4. Configure database

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

---

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- [LangChain](https://www.langchain.com/) - Agent framework
- [MCP](https://modelcontextprotocol.io/) - Model Context Protocol
- [Groq](https://groq.com/) - Fast LLM inference
- [FastAPI](https://fastapi.tiangolo.com/) - Web framework
- [Render](https://render.com/) - Free hosting

---

## 📞 Contact

**Author**: Rahul Kumar  
**GitHub**: [@rkumar49](https://github.com/rkumar49)  
