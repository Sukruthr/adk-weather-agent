# Weather Agent

A multi-agent conversational system built with Google ADK (Agent Development Kit) that provides weather information and handles greetings and farewells through specialized sub-agents.

## Overview

This project demonstrates a hierarchical agent architecture where a root agent coordinates specialized sub-agents to handle different types of user interactions. The system uses Google's Gemini models to power intelligent conversations and integrates with the wttr.in API to provide real-time weather information.

## Features

- 🌤️ **Weather Information**: Fetch current weather data for any location using the wttr.in API
- 👋 **Greeting Agent**: Specialized agent for handling greetings and introductions
- 👋 **Farewell Agent**: Specialized agent for handling goodbye messages
- 🤖 **Multi-Agent Architecture**: Hierarchical agent system with a root coordinator agent
- 💾 **Session Management**: In-memory session management for conversation context
- 🔧 **Tool Integration**: Custom tools for weather fetching and greetings

## Architecture

The project uses a multi-agent architecture:

- **Root Agent**: Main coordinator that handles weather requests and delegates greetings/farewells to specialized sub-agents
  - Model: `gemini-3-flash-preview`
  - Tools: `get_weather`
  - Sub-agents: `greeting_agent`, `farewell_agent`

- **Greeting Agent**: Handles simple greetings and hellos
  - Model: `gemini-2.5-flash`
  - Tools: `say_hello`

- **Farewell Agent**: Handles farewells and goodbye messages
  - Model: `gemini-2.5-flash`
  - Tools: `say_goodbye`

## Prerequisites

- Python 3.12 or higher
- Google ADK access and API credentials
- Internet connection (for weather API)

## Installation

1. Clone the repository:
```bash
git clone repo
cd adk-weather-agent
```

2. Create a virtual environment (recommended):
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

Or using `uv` (if available):
```bash
uv sync
```

## Configuration

1. Create a `.env` file in the root directory:
```bash
cp .env.example .env  # If you have an example file
```

2. Add your Google ADK API credentials and configuration to the `.env` file:
```env
GOOGLE_API_KEY=your_api_key_here
# Add other required environment variables
```

**Note**: The `.env` file is already included in `.gitignore` to keep your credentials secure.

## Project Structure

```
adk-weather-agent/
├── main.py                 # Main entry point
├── my_agent/
│   ├── __init__.py        # Package initialization
│   └── agent.py           # Agent definitions and configuration
├── requirements.txt       # Python dependencies
├── pyproject.toml         # Project metadata and dependencies
├── .gitignore            # Git ignore rules
└── README.md             # This file
```

## Usage

### Running the Agent

The agent system is configured in `my_agent/agent.py`. To use it:

1. Ensure your `.env` file is configured with the necessary API keys
2. Import and use the agent in your application:

```python
from my_agent.agent import runner_root, session

# Use runner_root to process user queries
response = runner_root.run("What's the weather in London?")
```

### Example Interactions

- **Weather Query**: "What's the weather in New York?"
- **Greeting**: "Hello" or "Hi there"
- **Farewell**: "Goodbye" or "See you later"

## Dependencies

- `google-adk>=1.21.0`: Google Agent Development Kit
- `python-dotenv>=1.2.1`: Environment variable management

## Development

### Code Structure

- **Agent Definitions**: All agents (root, greeting, farewell) are defined in `my_agent/agent.py`
- **Tools**: Custom tools like `get_weather`, `say_hello`, and `say_goodbye` are implemented as Python functions
- **Session Management**: Uses `InMemoryMemoryService` for session storage


