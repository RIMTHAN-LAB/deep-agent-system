# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

### Development Commands
```bash
# Install dependencies
pip install -r requirements.txt

# Run the LangGraph server locally
langgraph dev

# Test the research agent locally
langgraph test

# Deploy the agent
langgraph deploy
```

### Environment Setup
Ensure `.env` file exists with:
```
TAVILY_API_KEY=your_tavily_api_key_here
```

## Architecture Overview

This is a **LangGraph-based research agent system** that leverages deep agents for conducting thorough research and generating comprehensive reports.

### Core Components

1. **Main Agent (`research_agent.py`)**
   - Entry point defined in `langgraph.json` as `research.agent`
   - Orchestrates research tasks using sub-agents
   - Manages report generation workflow with critique cycles
   - Files are written to `question.txt` (user query) and `final_report.md` (output)

2. **Sub-Agents Architecture**
   - **Research Sub-Agent**: Conducts focused research on single topics using Tavily search
   - **Critique Sub-Agent**: Reviews and critiques the generated report for quality improvements
   - Agents communicate through file-based outputs

3. **Tool Integration**
   - `internet_search`: Tavily-powered web search with configurable parameters (max_results, topic, raw_content)
   - Supports general, news, and finance topic searches

### Key Workflow Patterns

1. **Research Flow**:
   - User question → Save to `question.txt`
   - Break down complex topics into sub-questions
   - Call multiple research agents in parallel for sub-topics
   - Aggregate findings → Write to `final_report.md`
   - Critique → Refine → Repeat until satisfied

2. **Report Generation**:
   - Markdown-formatted with proper heading hierarchy
   - Citations with numbered references and Sources section
   - Language detection from user query (multilingual support)
   - Structured based on question type (comparison, list, overview)

### Important Configuration

- **Recursion Limit**: Set to 1000 for deep research chains
- **LangGraph Config**: Uses `inmem` checkpoint for development
- **DeepAgents Framework**: Custom framework for sub-agent orchestration