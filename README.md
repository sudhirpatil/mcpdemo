# MCP Demo Project

A demonstration project showcasing the use of Model Context Protocol (MCP) with browser automation capabilities.

## Overview

This project demonstrates how to use the `mcp_use` library with MCPClient to connect any LLM to MCP tools through a unified interface. It includes browser automation capabilities using Playwright MCP server.

## Features

- Browser automation using Playwright MCP
- Integration with LangChain and Groq LLM
- DuckDuckGo search capabilities
- Restaurant search and discovery functionality
- Environment variable configuration

## Project Structure

```
mcpdemo/
├── app.py              # Main application with browser automation
├── main.py             # Alternative main file
├── browser_mcp.json    # MCP configuration file
├── pyproject.toml      # Python project configuration
├── .gitignore          # Git ignore rules
└── README.md           # This file
```

## Setup

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd mcpdemo
   ```

2. **Install dependencies:**
   ```bash
   pip install -e .
   ```

3. **Set up environment variables:**
   Create a `.env` file in the project root:
   ```bash
   GROQ_API_KEY=your_groq_api_key_here
   ```

4. **Run the application:**
   ```bash
   python app.py
   ```

## Dependencies

- `langchain-groq>=0.3.8` - LangChain integration with Groq
- `langchain-openai>=0.3.33` - LangChain integration with OpenAI
- `mcp-use>=1.3.10` - MCP client library

## Usage

The application demonstrates browser automation for finding restaurants in San Francisco using DuckDuckGo search. It showcases:

- Web search capabilities
- Browser automation
- LLM integration
- MCP tool usage

## Configuration

The MCP configuration is stored in `browser_mcp.json` and includes settings for the Playwright MCP server.

## License

This project is for demonstration purposes.
# mcpdemo
