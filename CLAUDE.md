# CLAUDE.md - AI Assistant Guide for ProTools Crew

**Purpose:** This document provides comprehensive context for AI assistants (like Claude, GPT, etc.) working on the ProTools Crew codebase.

**Last Updated:** January 18, 2025
**Project Version:** 0.1.0

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Codebase Architecture](#codebase-architecture)
3. [Development Workflows](#development-workflows)
4. [Key Conventions](#key-conventions)
5. [Common Tasks](#common-tasks)
6. [Troubleshooting](#troubleshooting)
7. [Testing Guidelines](#testing-guidelines)
8. [API Reference](#api-reference)

---

## Project Overview

### What This Project Does

ProTools Crew is a multi-agent AI automation system built on the crewAI framework. It:

1. **Fetches** Trello cards from a TODO list
2. **Researches** AI topics on those cards using Reddit/web search (Tavily API)
3. **Generates** structured, actionable articles from research findings
4. **Updates** Trello cards with articles as comments and moves them to DOING list

### Tech Stack Summary

```yaml
Framework: crewAI (0.95.x)
Language: Python 3.10-3.12
Package Manager: UV
AI Model: OpenAI GPT-4o
External APIs:
  - OpenAI API (language models)
  - Tavily API (Reddit/web search)
  - Trello REST API (project management)
Data Validation: Pydantic
Environment: python-dotenv
```

### Project Status

- **Version:** 0.1.0 (Beta)
- **Status:** ✅ Functional - All core features working
- **Last Major Update:** January 18, 2025 (README cleanup)
- **Code Quality:** Clean, well-structured, minimal technical debt

---

## Codebase Architecture

### Directory Structure

```
noob-vs-pro-tools/
│
├── README.md                    # User-facing documentation
├── UPDATES.md                   # Detailed project status report
├── CLAUDE.md                    # This file - AI assistant guide
├── .env.example                 # Environment variable template
├── .gitignore                   # Git exclusions
├── pyproject.toml               # Python project configuration
├── uv.lock                      # Dependency lockfile (532KB)
│
├── knowledge/                   # User preferences (crewAI feature)
│   └── user_preference.txt      # User profile data
│
└── src/pro_tools/               # Main source code
    │
    ├── __init__.py              # Package initialization
    ├── main.py                  # Entry point (run/train/test/replay)
    ├── crew.py                  # Core orchestration class
    │
    ├── config/                  # YAML configuration
    │   ├── agents.yaml          # 3 agent definitions
    │   └── tasks.yaml           # 3 task definitions
    │
    ├── models/                  # Pydantic data models
    │   ├── article.py           # Article model (Section, Article)
    │   └── research.py          # Research model (Topic, Research)
    │
    ├── tools/                   # Custom crewAI tools
    │   ├── __init__.py
    │   ├── RedditSearchTool.py  # Tavily Reddit search wrapper
    │   ├── TrelloAddCardCommentTool.py  # POST comment to card
    │   └── TrelloUpdateCardTool.py      # PUT update to card
    │
    └── utils/                   # Utility functions
        └── trello_utils.py      # Trello API helpers
```

### Key Files Explained

#### `src/pro_tools/main.py` (59 lines)
**Purpose:** CLI entry point with four execution modes

```python
def run():      # Normal execution - runs the crew once
def train():    # Training mode - n iterations with feedback
def replay():   # Replay from specific task ID
def test():     # Test with specific OpenAI model
```

**Usage:**
```bash
crewai run              # Calls run()
pro_tools train 5 output.json   # Calls train()
pro_tools replay <task-id>      # Calls replay()
pro_tools test 3 gpt-4          # Calls test()
```

#### `src/pro_tools/crew.py` (111 lines)
**Purpose:** Core orchestration - defines agents, tasks, and crew

**Key Components:**
- `@CrewBase` decorator: Marks as crewAI crew class
- `@before_kickoff`: Fetches Trello cards before execution
- `@agent` methods: Define three agents (researcher, writer, trello_manager)
- `@task` methods: Define three tasks (research_task, article_task, trello_update_task)
- `@crew` method: Assembles agents and tasks into sequential crew

**Important Method:**
```python
@before_kickoff
def prepare_inputs(self, inputs: Dict[str, Any]):
    # Fetches cards from TRELLO_TOOD_LIST_ID (note the typo)
    # Adds them to inputs["trello_cards"]
    # Returns updated inputs dict
```

#### `src/pro_tools/config/agents.yaml` (34 lines)
**Purpose:** Declarative agent configuration

**Structure:**
```yaml
researcher:
  role: Senior AI Researcher
  goal: Research and uncover actionable insights...
  backstory: ...

writer:
  role: Content Creator for AI Developer Insights
  goal: Create clear, concise, and actionable articles...
  backstory: ...

trello_manager:
  role: Workflow Manager
  goal: Ensure that research articles are accurately saved...
  backstory: ...
```

**Tools Assignment:**
- `researcher`: Uses RedditTavilySearchTool
- `writer`: No tools (pure LLM)
- `trello_manager`: Uses TrelloAddCardCommentTool, TrelloUpdateCardTool

#### `src/pro_tools/config/tasks.yaml` (89 lines)
**Purpose:** Declarative task configuration

**Structure for Each Task:**
```yaml
task_name:
  description: >
    Detailed instructions for the agent...
  expected_output: >
    Description of expected output format...
  agent: agent_name
```

**Task Flow:**
```
research_task → article_task → trello_update_task
     ↓              ↓                  ↓
researcher      writer         trello_manager
```

#### `src/pro_tools/models/` (16 lines each)
**Purpose:** Pydantic models for structured output validation

**research.py:**
```python
class Topic(BaseModel):
    id: int          # Trello card ID
    name: str        # Topic name
    research: str    # Markdown research content

class Research(BaseModel):
    research_topics: List[Topic]
```

**article.py:**
```python
class Section(BaseModel):
    id: int          # Trello card ID
    name: str        # Topic name
    article: str     # Markdown article content

class Article(BaseModel):
    sections: List[Section]
```

#### `src/pro_tools/tools/` (Custom crewAI Tools)
**Purpose:** Implement external API integrations as crewAI tools

**Tool Pattern:**
```python
from crewai.tools import BaseTool
from pydantic import BaseModel, Field

class ToolNameInput(BaseModel):
    """Input schema for ToolName."""
    param1: str = Field(..., description="...")

class ToolName(BaseTool):
    name: str = "Tool Display Name"
    description: str = "What this tool does"
    args_schema: Type[BaseModel] = ToolNameInput

    def _run(self, param1: str, **kwargs) -> str:
        # Implementation
        return "Result"
```

**Existing Tools:**
1. **RedditTavilySearchTool**: Searches Reddit via Tavily API
2. **TrelloAddCardCommentTool**: Adds comment to Trello card
3. **TrelloUpdateCardTool**: Updates Trello card (name, desc, list, etc.)

#### `src/pro_tools/utils/trello_utils.py` (56 lines)
**Purpose:** Shared Trello API utility functions

**Methods:**
- `get_full_board_id()`: Converts short board ID to full ID
- `get_board_lists()`: Fetches all lists from a board
- `get_cards_in_list(list_id)`: Fetches all cards from a specific list

**Returns:** List of dicts with `id` and `name` keys

---

## Development Workflows

### Setting Up Development Environment

```bash
# 1. Clone repository
git clone <repo-url>
cd noob-vs-pro-tools

# 2. Install UV package manager
pip install uv

# 3. Install dependencies
uv install

# 4. Copy environment template
cp .env.example .env

# 5. Fill in .env with real API keys
# OPENAI_API_KEY=sk-...
# TRELLO_API_KEY=...
# TRELLO_API_TOKEN=...
# TAVILY_API_KEY=...
# etc.

# 6. Verify installation
crewai run --help
```

### Running the Project

```bash
# Normal execution (production)
crewai run

# Or using entry point
pro_tools

# Training mode (5 iterations, save to file)
pro_tools train 5 training_output.json

# Replay from specific task
pro_tools replay <task-id-from-previous-run>

# Test with specific model
pro_tools test 3 gpt-4o
```

### Adding a New Agent

1. **Define in `config/agents.yaml`:**
```yaml
my_new_agent:
  role: Role Title
  goal: What this agent should achieve
  backstory: Background context for the agent
```

2. **Add method in `crew.py`:**
```python
@agent
def my_new_agent(self) -> Agent:
    """Creates the 'my_new_agent' agent."""
    return Agent(
        config=self.agents_config["my_new_agent"],
        tools=[],  # Add tools if needed
        verbose=True,
    )
```

3. **Agent automatically added to crew via `self.agents`**

### Adding a New Task

1. **Define in `config/tasks.yaml`:**
```yaml
my_new_task:
  description: >
    Detailed instructions for what to do...
  expected_output: >
    Format of expected output...
  agent: agent_name_to_assign
```

2. **Add method in `crew.py`:**
```python
@task
def my_new_task(self) -> Task:
    """Creates the 'my_new_task'."""
    return Task(
        config=self.tasks_config["my_new_task"],
        output_file="output_filename.txt",  # Optional
        output_pydantic=MyModel,  # Optional for validation
    )
```

3. **Task automatically added to crew via `self.tasks`**
4. **Tasks execute in order defined in crew.py**

### Adding a New Tool

1. **Create file in `src/pro_tools/tools/MyNewTool.py`:**

```python
from typing import Type
from crewai.tools import BaseTool
from pydantic import BaseModel, Field
import os

class MyNewToolInput(BaseModel):
    """Input schema for MyNewTool."""
    param1: str = Field(..., description="Description of param1")
    param2: int = Field(default=10, description="Description of param2")

class MyNewTool(BaseTool):
    name: str = "My New Tool"
    description: str = "Does something specific and useful"
    args_schema: Type[BaseModel] = MyNewToolInput

    def _run(self, param1: str, param2: int = 10) -> str:
        """
        Execute the tool logic.

        Args:
            param1: First parameter
            param2: Second parameter

        Returns:
            Result string or error message
        """
        try:
            # Your implementation here
            result = f"Processed {param1} with {param2}"
            return result
        except Exception as e:
            return f"Error: {str(e)}"

# Optional: Test section
if __name__ == "__main__":
    tool = MyNewTool()
    result = tool._run(param1="test", param2=5)
    print(result)
```

2. **Import and assign to agent in `crew.py`:**

```python
from pro_tools.tools.MyNewTool import MyNewTool

@agent
def my_agent(self) -> Agent:
    return Agent(
        config=self.agents_config["my_agent"],
        tools=[MyNewTool()],  # Add your tool here
        verbose=True,
    )
```

### Modifying Existing Code

**Before making changes:**
1. Read the relevant file completely
2. Understand the data flow (input → processing → output)
3. Check if the file has dependencies (imports, env vars)
4. Consider impact on other components

**When editing:**
1. Preserve existing patterns and conventions
2. Maintain consistent indentation (4 spaces)
3. Update docstrings if changing behavior
4. Test changes before committing

---

## Key Conventions

### Code Style

**Python Style:**
- **Indentation:** 4 spaces (no tabs)
- **Line Length:** ~88 characters (Black formatter default)
- **Naming:**
  - Classes: `PascalCase` (e.g., `TrelloUtils`)
  - Functions/methods: `snake_case` (e.g., `get_cards_in_list`)
  - Constants: `UPPER_SNAKE_CASE` (e.g., `TRELLO_API_KEY`)
  - Private: Prefix with `_` (e.g., `_run`)
- **Docstrings:** Triple-quoted strings for functions/classes
- **Type Hints:** Use where helpful (Pydantic enforces types)

**YAML Style:**
- **Indentation:** 2 spaces
- **Multi-line strings:** Use `>` for folded or `|` for literal
- **Keys:** lowercase with underscores (e.g., `research_task`)

### Environment Variables

**Naming Pattern:** `SERVICE_PURPOSE_TYPE`

**Current Variables:**
```bash
# AI Model
MODEL=gpt-4o

# OpenAI
OPENAI_API_KEY=sk-...

# Trello
TRELLO_API_KEY=...
TRELLO_API_TOKEN=...
TRELLO_SHORT_BOARD_ID=...     # Short form (e.g., "kCzXoL9N")
TRELLO_BOARD_ID=...           # Full form (e.g., "678...")
TRELLO_TOOD_LIST_ID=...       # Note: Typo (should be TODO)
TRELLO_DOING_LIST_ID=...

# Tavily
TAVILY_API_KEY=tvly-...
```

**Usage in Code:**
```python
import os
from dotenv import load_dotenv

load_dotenv()  # Load from .env file

api_key = os.getenv("TRELLO_API_KEY")
if not api_key:
    raise ValueError("Environment variable 'TRELLO_API_KEY' is not set.")
```

### Error Handling Patterns

**Current Pattern (basic):**
```python
if not api_key:
    return "Error: TRELLO_API_KEY environment variable not set."
```

**Recommended Pattern (for new code):**
```python
import logging

logger = logging.getLogger(__name__)

def my_function():
    try:
        # Main logic
        result = do_something()
        return result
    except SpecificError as e:
        logger.error(f"Specific error occurred: {e}")
        return f"Error: {str(e)}"
    except Exception as e:
        logger.exception("Unexpected error")
        raise
```

### File Naming

- **Python modules:** `snake_case.py` (e.g., `trello_utils.py`)
- **Classes:** Match file name in PascalCase (e.g., `TrelloUtils` in `trello_utils.py`)
- **Config files:** `lowercase.yaml` (e.g., `agents.yaml`)
- **Output files:** `lowercase.txt` (e.g., `research.txt`, `article.txt`)

### Import Organization

**Standard order:**
```python
# 1. Standard library imports
import os
import sys
from typing import Any, Dict, List

# 2. Third-party imports
import requests
from crewai import Agent, Crew, Process, Task
from pydantic import BaseModel, Field

# 3. Local imports
from pro_tools.models.article import Article
from pro_tools.tools.MyTool import MyTool
```

### Pydantic Model Patterns

**Always include:**
- Type hints for all fields
- `Field(...)` with descriptions
- Docstring for the class

**Example:**
```python
from pydantic import BaseModel, Field

class MyModel(BaseModel):
    """
    Description of what this model represents.
    """
    id: int = Field(..., description="Unique identifier")
    name: str = Field(..., description="Display name")
    items: List[str] = Field(
        default_factory=list,
        description="List of item names"
    )
```

---

## Common Tasks

### Task: Debug Why Crew Isn't Working

**Checklist:**
1. ✅ Check `.env` file exists and has all required variables
2. ✅ Verify API keys are valid (try in Postman/curl)
3. ✅ Check Trello TODO list has cards
4. ✅ Look for error messages in output
5. ✅ Verify Python version (3.10-3.12)
6. ✅ Check crewAI version: `pip show crewai`
7. ✅ Run with verbose output: already enabled in `crew.py`

**Common Issues:**
- **No Trello cards:** Add cards to TODO list manually
- **API rate limit:** Wait and retry
- **Invalid API key:** Regenerate in service console
- **Wrong env var name:** Check for typos (especially `TRELLO_TOOD_LIST_ID`)

### Task: Add Support for a New External API

**Steps:**

1. **Install SDK/client library:**
```bash
uv add api-client-package
```

2. **Add API credentials to `.env.example`:**
```bash
NEW_API_KEY=...
NEW_API_SECRET=...
```

3. **Create tool in `src/pro_tools/tools/NewApiTool.py`:**
```python
class NewApiTool(BaseTool):
    name: str = "New API Tool"
    description: str = "Interacts with New API"
    args_schema: Type[BaseModel] = NewApiToolInput

    def _run(self, query: str) -> str:
        api_key = os.getenv("NEW_API_KEY")
        # Call API and return results
```

4. **Assign to agent in `crew.py`:**
```python
@agent
def my_agent(self) -> Agent:
    return Agent(
        config=self.agents_config["my_agent"],
        tools=[NewApiTool()],
        verbose=True,
    )
```

5. **Update README with setup instructions**

### Task: Change Trello Workflow (e.g., TODO → REVIEW → DONE)

**Current behavior:** Cards move from TODO to DOING

**To change:**

1. **Add new list ID to `.env`:**
```bash
TRELLO_REVIEW_LIST_ID=...
TRELLO_DONE_LIST_ID=...
```

2. **Modify `TrelloUpdateCardTool.py` logic:**
```python
# Line 79-80 currently hardcodes DOING list
if "idList" in query:
    query["idList"] = os.getenv("TRELLO_DOING_LIST_ID")

# Change to accept parameter or use different list
if "idList" in query:
    # Use the provided idList value instead of hardcoding
    query["idList"] = kwargs.get("target_list_id", os.getenv("TRELLO_DOING_LIST_ID"))
```

3. **Update `config/tasks.yaml` trello_update_task description:**
```yaml
trello_update_task:
  description: >
    Move cards to REVIEW list instead of DOING...
```

4. **Test the change**

### Task: Switch to a Different AI Model

**Current model:** GPT-4o (from `.env`)

**To change:**

1. **Update `.env`:**
```bash
MODEL=gpt-3.5-turbo  # or gpt-4, claude-3, etc.
```

2. **If using non-OpenAI model:**
   - Install appropriate crewAI LLM integration
   - Update `crew.py` to configure LLM explicitly:
   ```python
   from langchain_anthropic import ChatAnthropic

   @crew
   def crew(self) -> Crew:
       llm = ChatAnthropic(model="claude-3-opus-20240229")
       return Crew(
           agents=self.agents,
           tasks=self.tasks,
           process=Process.sequential,
           verbose=True,
           llm=llm,  # Add this
       )
   ```

3. **Test with new model**

### Task: Export Research to Different Format (PDF, JSON, etc.)

**Current behavior:** Outputs to `.txt` files

**To add JSON export:**

1. **Modify task in `crew.py`:**
```python
@task
def research_task(self) -> Task:
    return Task(
        config=self.tasks_config["research_task"],
        output_file="research.json",  # Change extension
        output_pydantic=Research,
    )
```

2. **Pydantic models automatically serialize to JSON**

**To add PDF export:**

1. **Install PDF library:**
```bash
uv add reportlab
# or
uv add fpdf2
```

2. **Create utility function in `src/pro_tools/utils/pdf_utils.py`:**
```python
def export_to_pdf(article: Article, filename: str):
    # Use reportlab/fpdf2 to create PDF
    pass
```

3. **Call in `main.py` after crew execution:**
```python
def run():
    result = ProTools().crew().kickoff()
    # Export to PDF
    from pro_tools.utils.pdf_utils import export_to_pdf
    export_to_pdf(result, "output.pdf")
```

---

## Troubleshooting

### Issue: `ValueError: Environment variable 'TRELLO_TOOD_LIST_ID' is not set.`

**Cause:** Missing or incorrect environment variable

**Fix:**
1. Check `.env` file exists in project root
2. Verify `TRELLO_TOOD_LIST_ID` is set (note the typo - it's "TOOD" not "TODO")
3. Get list ID from Trello:
   ```bash
   # Get board lists
   curl "https://api.trello.com/1/boards/{BOARD_ID}/lists?key={KEY}&token={TOKEN}"
   ```
4. Copy the TODO list ID to `.env`

**Permanent Fix:**
Rename the variable to `TRELLO_TODO_LIST_ID` (fix the typo)

### Issue: `crewai: command not found`

**Cause:** Dependencies not installed or UV not in PATH

**Fix:**
```bash
# Install UV
pip install uv

# Install dependencies
uv install

# Verify crewAI is installed
uv pip list | grep crewai
```

### Issue: Research Task Returns Empty Results

**Possible Causes:**
1. Tavily API key invalid/expired
2. Search query too specific
3. Rate limit exceeded
4. Network connectivity issues

**Debug Steps:**
1. **Test Tavily API directly:**
```python
from tavily import TavilyClient
client = TavilyClient(api_key=os.getenv("TAVILY_API_KEY"))
response = client.search("test query")
print(response)
```

2. **Check API key validity** in Tavily dashboard
3. **Try simpler search query** in task description
4. **Check network connection**

### Issue: Trello Cards Not Updating

**Possible Causes:**
1. Invalid Trello API credentials
2. Card ID doesn't exist
3. Insufficient permissions
4. Wrong list ID

**Debug Steps:**
1. **Test API credentials:**
```bash
curl "https://api.trello.com/1/members/me?key={KEY}&token={TOKEN}"
```

2. **Verify card exists:**
```bash
curl "https://api.trello.com/1/cards/{CARD_ID}?key={KEY}&token={TOKEN}"
```

3. **Check permissions:** Ensure token has write access

4. **Enable debug prints in `TrelloUpdateCardTool.py`** (lines 74-76 already exist)

### Issue: Python Version Incompatibility

**Error:** `Requires Python >=3.10,<3.13`

**Fix:**
```bash
# Check current version
python --version

# Install compatible version via pyenv
pyenv install 3.11
pyenv local 3.11

# Or use system Python if compatible
python3.11 -m venv venv
source venv/bin/activate
```

### Issue: Out of Memory / API Timeout

**Cause:** Processing too many topics at once

**Fix:**
1. **Reduce batch size:** Limit cards in TODO list
2. **Increase timeout:** Modify crewAI settings
3. **Use cheaper model:** Switch to GPT-3.5-turbo in `.env`
4. **Process sequentially:** Already the default, but verify in `crew.py`

### Issue: Costs Too High

**Monitoring:**
1. Check OpenAI dashboard for usage
2. Estimate: ~$0.10-0.50 per run with 5 topics

**Optimization:**
1. **Use GPT-3.5-turbo** for research (cheaper)
2. **Reduce context length** in task descriptions
3. **Limit topics per run**
4. **Cache results** to avoid re-processing

---

## Testing Guidelines

### Current State
⚠️ **No formal tests currently exist**

### Recommended Testing Structure

```
tests/
├── __init__.py
├── test_tools/
│   ├── test_reddit_search_tool.py
│   ├── test_trello_add_comment_tool.py
│   └── test_trello_update_card_tool.py
├── test_utils/
│   └── test_trello_utils.py
├── test_models/
│   ├── test_article.py
│   └── test_research.py
├── test_integration/
│   └── test_full_pipeline.py
└── conftest.py  # Pytest fixtures
```

### Setting Up Testing

```bash
# Install pytest
uv add pytest pytest-cov pytest-mock

# Create tests directory
mkdir -p tests/test_tools tests/test_utils tests/test_models tests/test_integration

# Run tests
pytest

# With coverage
pytest --cov=src/pro_tools --cov-report=html
```

### Example Unit Test

**File: `tests/test_tools/test_trello_add_comment_tool.py`**

```python
import pytest
from unittest.mock import patch, MagicMock
from pro_tools.tools.TrelloAddCardCommentTool import TrelloAddCardCommentTool

@pytest.fixture
def tool():
    """Fixture to create tool instance."""
    return TrelloAddCardCommentTool()

@pytest.fixture
def mock_env():
    """Mock environment variables."""
    with patch.dict('os.environ', {
        'TRELLO_API_KEY': 'test_key',
        'TRELLO_API_TOKEN': 'test_token'
    }):
        yield

def test_add_comment_success(tool, mock_env):
    """Test successful comment addition."""
    with patch('requests.post') as mock_post:
        # Setup mock response
        mock_response = MagicMock()
        mock_response.status_code = 200
        mock_post.return_value = mock_response

        # Call tool
        result = tool._run(card_id="123", text="Test comment")

        # Assertions
        assert result == "Comment added successfully."
        mock_post.assert_called_once()

def test_add_comment_missing_api_key(tool):
    """Test error when API key is missing."""
    with patch.dict('os.environ', {}, clear=True):
        result = tool._run(card_id="123", text="Test")
        assert "Error: TRELLO_API_KEY" in result

def test_add_comment_api_error(tool, mock_env):
    """Test handling of API error response."""
    with patch('requests.post') as mock_post:
        mock_response = MagicMock()
        mock_response.status_code = 404
        mock_response.text = "Card not found"
        mock_post.return_value = mock_response

        result = tool._run(card_id="invalid", text="Test")

        assert "Error: 404" in result
        assert "Card not found" in result
```

### Example Integration Test

**File: `tests/test_integration/test_full_pipeline.py`**

```python
import pytest
from unittest.mock import patch, MagicMock
from pro_tools.crew import ProTools

@pytest.fixture
def mock_all_apis():
    """Mock all external API calls."""
    with patch('pro_tools.utils.trello_utils.requests.get') as mock_trello, \
         patch('requests.post') as mock_tavily, \
         patch('requests.put') as mock_trello_update:

        # Setup Trello mock responses
        mock_trello.return_value.json.return_value = [
            {"id": "1", "name": "Test Topic 1"},
            {"id": "2", "name": "Test Topic 2"}
        ]

        yield {
            'trello_get': mock_trello,
            'tavily': mock_tavily,
            'trello_update': mock_trello_update
        }

@pytest.mark.integration
def test_full_crew_execution(mock_all_apis):
    """Test complete crew execution flow."""
    # This would test the full pipeline
    # Note: Requires mocking OpenAI calls as well
    pass
```

### Manual Testing Checklist

**Before Each Release:**
- [ ] Run `crewai run` with test Trello board
- [ ] Verify research output in `research.txt`
- [ ] Verify article output in `article.txt`
- [ ] Check Trello cards have comments
- [ ] Verify cards moved to DOING list
- [ ] Test with different AI topics
- [ ] Check API costs are reasonable
- [ ] Verify error messages are helpful

---

## API Reference

### Trello API

**Documentation:** https://developer.atlassian.com/cloud/trello/rest/

**Authentication:**
```
?key={TRELLO_API_KEY}&token={TRELLO_API_TOKEN}
```

**Endpoints Used:**

1. **Get Board Lists**
```http
GET /1/boards/{board_id}/lists
Response: [{"id": "...", "name": "...", ...}]
```

2. **Get Cards in List**
```http
GET /1/lists/{list_id}/cards
Response: [{"id": "...", "name": "...", "desc": "...", ...}]
```

3. **Add Comment to Card**
```http
POST /1/cards/{card_id}/actions/comments
Body: ?text={comment_text}
Response: {"id": "...", ...}
```

4. **Update Card**
```http
PUT /1/cards/{card_id}
Body: ?name={new_name}&desc={new_desc}&idList={new_list_id}
Response: {"id": "...", ...}
```

**Rate Limits:**
- 100 requests per 10 seconds per API key
- 300 requests per 10 seconds per token

### Tavily API

**Documentation:** https://docs.tavily.com/

**Python SDK:**
```python
from tavily import TavilyClient
client = TavilyClient(api_key="tvly-...")
response = client.search(query="AI news", max_results=5)
```

**Response Format:**
```json
{
  "results": [
    {
      "title": "...",
      "url": "...",
      "content": "...",
      "score": 0.95
    }
  ]
}
```

### OpenAI API

**Documentation:** https://platform.openai.com/docs/

**Models Used:**
- `gpt-4o` (default) - Most capable, higher cost
- Can use `gpt-3.5-turbo` for lower cost

**Pricing (approximate):**
- GPT-4o: $2.50/1M input tokens, $10/1M output tokens
- GPT-3.5-turbo: $0.50/1M input tokens, $1.50/1M output tokens

**crewAI Integration:**
Uses LangChain under the hood, configured via environment variables.

---

## Project-Specific Context

### Known Issues

1. **Environment Variable Typo** (`crew.py:27`)
   - Variable name: `TRELLO_TOOD_LIST_ID`
   - Should be: `TRELLO_TODO_LIST_ID`
   - Status: Functional but inconsistent
   - Priority: Low

2. **Debug Print Statements** (`TrelloUpdateCardTool.py:74-76`)
   - Using `print()` instead of logging
   - Status: Harmless but unprofessional
   - Priority: Low

3. **No Formal Testing**
   - Zero test coverage currently
   - Manual testing only
   - Priority: High

4. **Limited Error Handling**
   - Basic try-except blocks
   - No retry logic for API calls
   - Priority: Medium

### Future Enhancements (Not Yet Implemented)

1. **Logging Infrastructure**
   - Replace print() with logging module
   - Add log levels (DEBUG, INFO, ERROR)
   - Write logs to file

2. **Test Suite**
   - Unit tests for all tools
   - Integration tests for pipeline
   - >80% code coverage

3. **Advanced Features**
   - Support multiple Trello boards
   - Configurable workflow stages
   - Web UI for management
   - Scheduled execution

4. **Performance Optimization**
   - Parallel topic research
   - Caching for API calls
   - Cost optimization

### Development History

**Timeline:**
- **d7d104e** (Jan 12): First commit - crewAI template setup
- **c02a8dd**: Tasks 1-2 working (research + article)
- **1c945ed**: Task 3 complete - "it is working!!"
- **d9ef256**: Code cleanup
- **54991ae**: General cleanup
- **2cd329a** (Jan 18): README documentation update

**Current Branch:** `claude/document-repo-status-01BeVCr6g7T6soWBnj9ZQRQi`

---

## Quick Reference Commands

```bash
# Development
crewai run                              # Run the crew
pro_tools train 5 output.json           # Train with 5 iterations
pro_tools replay <task-id>              # Replay from task

# Dependencies
uv install                              # Install dependencies
uv add package-name                     # Add new dependency
uv remove package-name                  # Remove dependency

# Testing (when implemented)
pytest                                  # Run all tests
pytest tests/test_tools/                # Run specific directory
pytest --cov=src/pro_tools              # With coverage
pytest -v -s                            # Verbose with output

# Git
git status                              # Check status
git log --oneline -10                   # Recent commits
git diff                                # See changes

# Trello API (debugging)
curl "https://api.trello.com/1/boards/{BOARD_ID}/lists?key={KEY}&token={TOKEN}"
curl "https://api.trello.com/1/lists/{LIST_ID}/cards?key={KEY}&token={TOKEN}"

# Environment
python --version                        # Check Python version
uv pip list                             # List installed packages
```

---

## Getting Help

### Documentation Resources
- **crewAI Docs:** https://docs.crewai.com/
- **Trello API:** https://developer.atlassian.com/cloud/trello/rest/
- **Tavily Docs:** https://docs.tavily.com/
- **Pydantic Docs:** https://docs.pydantic.dev/

### Debugging Tips
1. Check `.env` file has all required variables
2. Look for error messages in console output
3. Test API keys individually (curl/Postman)
4. Enable verbose mode (already on by default)
5. Check `research.txt` and `article.txt` output files
6. Review Trello board for updated cards

### When Working on This Project
1. **Read first:** Understand before modifying
2. **Test locally:** Verify changes work
3. **Follow patterns:** Maintain consistency
4. **Document changes:** Update relevant docs
5. **Small commits:** Incremental changes are easier to review

---

**Document Version:** 1.0
**Last Updated:** January 18, 2025
**Maintained By:** AI Assistants + Project Contributors

For the most current project status, see `UPDATES.md`.
