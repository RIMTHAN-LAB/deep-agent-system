# Deep Agent Docker Setup

This Docker Compose configuration runs both the Deep Agent research backend and frontend UI.

## Prerequisites

1. **Docker and Docker Compose** installed on your system
2. **Tavily API Key** - Get one from [tavily.com](https://tavily.com)

## Quick Start

1. **Clone and navigate to the project directory**
   ```bash
   cd deep_agent
   ```

2. **Set up environment variables**
   ```bash
   cp .env.example .env
   ```
   
   Edit `.env` and add your Tavily API key:
   ```
   TAVILY_API_KEY=your_actual_tavily_api_key_here
   ```

3. **Build and start the services**
   ```bash
   docker-compose up --build
   ```

4. **Access the applications**
   - **Frontend UI**: http://localhost:3000
   - **Backend API**: http://localhost:2024

## Services

### Research Agent Backend (Port 2024)
- **Technology**: Python, LangGraph, Tavily
- **Purpose**: Handles research queries using deep agent architecture
- **Health Check**: `curl http://localhost:2024/health` (if endpoint exists)

### Deep Agents UI Frontend (Port 3000)
- **Technology**: Next.js, React, TypeScript
- **Purpose**: Web interface for interacting with the research agent
- **Access**: http://localhost:3000

## Usage

1. Open http://localhost:3000 in your browser
2. Enter your research question
3. The system will:
   - Break down complex queries into sub-questions
   - Use multiple research agents in parallel
   - Generate a comprehensive report with citations
   - Allow critique and refinement cycles

## Environment Variables

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `TAVILY_API_KEY` | API key for Tavily web search | Yes | - |
| `LANGSMITH_API_KEY` | API key for LangSmith tracing | No | demo-token |

## Docker Commands

```bash
# Build and start services
docker-compose up --build

# Start in background
docker-compose up -d

# Stop services
docker-compose down

# View logs
docker-compose logs -f

# Rebuild a specific service
docker-compose build research-agent
docker-compose build deep-agents-ui
```

## Development

For development, you might want to run services individually:

```bash
# Run only the backend
docker-compose up research-agent

# Run only the frontend (requires backend running)
docker-compose up deep-agents-ui
```

## Troubleshooting

1. **Port conflicts**: If ports 3000 or 2024 are in use, modify the port mappings in `docker-compose.yml`

2. **API key issues**: Ensure your Tavily API key is valid and has sufficient quota

3. **Build failures**: Clear Docker cache with `docker system prune -a` and rebuild

4. **Network issues**: Both services run on the same Docker network for internal communication