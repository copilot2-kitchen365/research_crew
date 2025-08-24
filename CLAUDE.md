# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a CrewAI-based research project that uses multi-agent AI systems to conduct comprehensive topic research and generate reports. The system consists of two agents: a Researcher and an Analyst working sequentially to gather information and produce structured reports.

## Key Commands

### Running the Project
```bash
crewai run
```
This initializes the research crew and runs the full research workflow, generating a report.md file in the output/ directory.

### Installation and Setup
```bash
pip install uv
crewai install
```
The project uses UV for dependency management. Make sure to add your OPENAI_API_KEY to the .env file.

### Direct Python Execution
```bash
python src/research_crew/main.py
```
Alternative way to run the research crew directly.

## Architecture

### Core Structure
- `src/research_crew/crew.py` - Main crew definition with agents and tasks
- `src/research_crew/main.py` - Entry point with configurable research topics
- `src/research_crew/config/agents.yaml` - Agent definitions (researcher, analyst)
- `src/research_crew/config/tasks.yaml` - Task configurations (research_task, analysis_task)

### Agent Workflow
1. **Researcher Agent**: Conducts initial research using SerperDevTool for web search
2. **Analyst Agent**: Processes research findings and creates structured reports
3. **Sequential Process**: Tasks run in sequence with context passing between agents

### Configuration System
- Agents and tasks are defined in YAML configuration files
- Dynamic topic injection using `{topic}` placeholders
- Output automatically saved to `output/report.md`

### Custom Tools
- Template for custom tools in `src/research_crew/tools/custom_tool.py`
- Uses Pydantic for input validation and type safety
- Researcher agent comes pre-configured with SerperDevTool for web research

## Key Files to Modify

- **Topic Configuration**: Change the research topic in `src/research_crew/main.py:14`
- **Agent Behavior**: Modify roles, goals, and backstories in `config/agents.yaml`
- **Task Instructions**: Update research focus and output requirements in `config/tasks.yaml`
- **Custom Tools**: Add new tools in the `tools/` directory following the BaseTool pattern