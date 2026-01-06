# AI Coding Agent Instructions for Business AI Agents Repository

## Critical Rules

1. **NO EMOJIS** - Never use emojis in code, comments, documentation, or responses
2. **VIRTUAL ENVIRONMENT ONLY** - Always use `.venv` at repository root, never global Python
3. **NO NEW MARKDOWN FILES** - Update existing docs in `docs/`, never create new documentation files unless explicitly requested
4. **TYPE HINTS EVERYWHERE** - All function signatures must include Python type hints
5. **COMMIT DISCIPLINE** - Use conventional commit prefixes: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`

## Repository Architecture

This is a **monorepo** containing multiple AI agent projects:

```
Business-AI-Agents/
├── projects/              # Individual agent projects (isolated)
│   └── inventory_intelligence/
├── shared/                # Reusable components across ALL projects
│   ├── azure_clients/     # Azure OpenAI, Cosmos DB clients
│   └── utilities/         # Logging, config helpers
└── docs/                  # Repository-level documentation
    ├── architecture.md
    ├── development_log.md
    └── lessons_learned.md
```

### Key Design Principle
Each project under `projects/` is **self-contained** with its own:
- `src/` - Source code
- `data/` - Data files (CSV now, Cosmos DB later)
- `tests/` - Test suite
- `requirements.txt` - Dependencies
- `README.md` - Project documentation

Shared code goes in `shared/` and is imported by projects.

## Tech Stack

- **Python 3.12.10** (verify with `python --version` in `.venv`)
- **Azure OpenAI** via Semantic Kernel
- **Semantic Kernel** (Microsoft's AI agent orchestration SDK)
- **Pydantic** for data validation
- **Pandas** for data manipulation
- **Streamlit** for demo interfaces
- **pytest** for testing

## Critical File Locations

### Configuration
- `.env` - Secrets (gitignored, created from `.env.example`)
- `.env.example` - Template showing required environment variables
- `projects/*/src/config/settings.py` - Per-project configuration management

### Azure Credentials (Required)
```
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_API_KEY=your-api-key
AZURE_OPENAI_DEPLOYMENT_NAME=gpt-4o
AZURE_OPENAI_API_VERSION=2024-02-15-preview
```

### Shared Azure Client Pattern
Always reuse `shared/azure_clients/openai_client.py` for Azure OpenAI connections:
```python
from shared.azure_clients.openai_client import get_azure_openai_client
client = get_azure_openai_client()
```

Never create multiple `CosmosClient` or OpenAI client instances per project.

## Development Workflows

### Running Code
```bash
# Always activate virtual environment first
.venv\Scripts\activate  # Windows
source .venv/bin/activate  # Linux/Mac

# Navigate to specific project
cd projects/inventory_intelligence

# Install project dependencies
pip install -r requirements.txt

# Run tests
pytest tests/

# Run Streamlit app (Phase 3)
streamlit run app/streamlit_demo.py
```

### Creating New Agent Tools
Agent tools are functions that the LLM can call. Pattern:

```python
# In projects/*/src/tools/inventory_tools.py
from typing import List, Optional
import pandas as pd
from pydantic import BaseModel

class InventoryResult(BaseModel):
    """Structured output for inventory queries."""
    product_id: str
    product_name: str
    current_stock: int
    reorder_point: int

def get_inventory_status(
    category: Optional[str] = None,
    low_stock_only: bool = False
) -> List[InventoryResult]:
    """
    Get current inventory status with optional filtering.
    
    Args:
        category: Filter by product category (e.g., "Laminate Flooring")
        low_stock_only: Only return products below reorder point
    
    Returns:
        List of inventory records matching criteria
    
    This function is callable by the agent to answer inventory questions.
    """
    # Implementation here
    pass
```

### Data Model (Inventory Intelligence)

**inventory.csv** - 50 products across 6 categories
- Laminate Flooring, Hardwood Flooring, Cabinet Hardware, Decorative Moldings, Installation Materials, Kitchen Countertops
- Fields: product_id, product_name, category, subcategory, unit_of_measure, current_stock, reorder_point, reorder_quantity, unit_cost, unit_price, supplier, lead_time_days, last_updated

**sales_history.csv** - 500-800 transactions over 6 months
- Realistic patterns: seasonality, customer segmentation (retail/contractor/designer), weekend trends
- Fields: transaction_id, date, product_id, quantity_sold, unit_price, total_amount, customer_type

### Agent Architecture Pattern

```python
# Semantic Kernel agent with tools
from semantic_kernel import Kernel
from semantic_kernel.connectors.ai.open_ai import AzureChatCompletion
from semantic_kernel.functions import KernelFunction

kernel = Kernel()
kernel.add_service(AzureChatCompletion(...))

# Register tools as kernel functions
kernel.add_function(
    plugin_name="inventory",
    function_name="get_status",
    function=get_inventory_status
)

# Agent reasons about which tool(s) to invoke
response = await kernel.invoke_prompt(user_query)
```

## Documentation Requirements

### When Making Changes
Update `docs/development_log.md` with:
- Date (January X, 2026 format)
- What was changed/added
- Why (reasoning behind decision)
- Results/outcomes

Example:
```markdown
### January 6, 2026 - Initial Project Structure
Created folder structure for inventory_intelligence project. Chose Semantic Kernel over LangChain for native Azure integration and enterprise features. Set up monorepo pattern to allow future projects to share Azure clients and utilities.
```

### Code Comments
- **Docstrings**: Every function, class, and module
- **Type hints**: All function parameters and returns
- **Inline comments**: Only for non-obvious logic
- **Why, not what**: Explain reasoning, not obvious actions

## Testing Patterns

```python
# tests/test_tools.py
import pytest
from src.tools.inventory_tools import get_inventory_status

def test_get_inventory_status_returns_all_products():
    """Test that get_inventory_status returns all products when no filters applied."""
    results = get_inventory_status()
    assert len(results) > 0
    assert all(isinstance(r.product_id, str) for r in results)

def test_get_inventory_status_filters_by_category():
    """Test category filtering returns only matching products."""
    results = get_inventory_status(category="Laminate Flooring")
    assert all(r.category == "Laminate Flooring" for r in results)
```

## Common Pitfalls to Avoid

1. **Don't create orphan scripts** - All code should be in proper module structure, not loose `.py` files
2. **Don't use global Python** - Always activate `.venv` before running any Python command
3. **Don't hardcode credentials** - Use environment variables via `python-dotenv`
4. **Don't create duplicate clients** - Reuse shared Azure clients
5. **Don't skip docstrings** - This is a learning project, explain everything
6. **Don't use notebooks for production** - Notebooks are for exploration only, move tested code to `src/`

## Migration Path: CSV to Cosmos DB

Phase 1 uses CSV files loaded into Pandas. Phase 4 migrates to Azure Cosmos DB:

### Why Cosmos DB?
- Demonstrates cloud-native architecture knowledge
- NoSQL document model fits inventory/sales data naturally
- Low latency for agent tool calls
- Global distribution (future multi-region scenarios)

### Cosmos DB Best Practices (When Implemented)
- **Partition Key**: Use `/category` for inventory, `/customer_type` for sales
- **Embedding vs Referencing**: Embed related data (e.g., product details with inventory)
- **Singleton Client**: Reuse `CosmosClient` from `shared/azure_clients/`
- **Hierarchical Partition Keys**: Consider for scaling beyond 20GB per partition
- **Use VS Code Extension**: `ms-azure-tools.azure-cosmos-db` for data inspection

## Project Phases

### Phase 1: Foundation (Current)
- Create structure
- Generate synthetic data
- Build Pydantic schemas
- Implement first tool

### Phase 2: Core Agent
- Azure OpenAI client
- Semantic Kernel integration
- All tools implemented
- Query testing

### Phase 3: Demo
- Streamlit interface
- Conversation history
- Portfolio polish

### Phase 4: Enhancements
- Weekly reports
- Email automation
- Cosmos DB migration

## Questions to Ask Before Coding

1. Does this belong in `projects/inventory_intelligence/src/` or `shared/`?
2. Have I activated `.venv`?
3. Do I need to update `docs/development_log.md` after this change?
4. Are type hints and docstrings included?
5. Is there a test for this functionality?
6. Am I reusing existing Azure clients from `shared/`?

## Learning Objectives

This is a portfolio project for a Data Scientist learning software engineering. Prioritize:
- **Clean code** over quick hacks
- **Documented decisions** over assumed knowledge
- **Testable design** over monolithic scripts
- **Reusable components** over duplication
- **Professional patterns** over "it works" code
