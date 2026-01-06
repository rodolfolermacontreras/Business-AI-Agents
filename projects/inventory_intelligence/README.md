# Inventory Intelligence Agent

An AI-powered assistant for managing inventory and sales analytics for a small business specializing in fitted kitchens, flooring materials, and decorative items.

## Overview

This agent uses Azure OpenAI and Microsoft Semantic Kernel to provide natural language querying of inventory data, sales pattern analysis, and intelligent reorder recommendations.

### Business Context

Target user: Owner of a small company selling:
- Fitted kitchens and kitchen components
- Flooring materials (hardwood, laminate)
- Decorative items for homes and offices

The agent helps answer questions like:
- "What's my current stock of oak laminate flooring?"
- "Which products sold best last month?"
- "What do I need to reorder this week?"
- "Show me low-stock items by category"

## Architecture

```
User Query (natural language)
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│                    INVENTORY AGENT                          │
│              (Semantic Kernel + Azure OpenAI)               │
│                                                             │
│  Receives questions, reasons about which tools to call,     │
│  executes them, and synthesizes natural language responses  │
└─────────────────────────────────────────────────────────────┘
         │
         │ Selects and invokes appropriate tools
         ▼
┌─────────────────────────────────────────────────────────────┐
│                         TOOLS                                │
├───────────────────┬───────────────────┬─────────────────────┤
│ get_inventory     │ get_sales_summary │ get_reorder         │
│ _status           │                   │ _recommendations    │
├───────────────────┼───────────────────┼─────────────────────┤
│ Returns current   │ Returns sales     │ Analyzes stock vs   │
│ stock levels,     │ metrics for a     │ velocity and        │
│ filters by        │ date range,       │ suggests reorders   │
│ category/product  │ product, category │                     │
└───────────────────┴───────────────────┴─────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│                      DATA LAYER                              │
│                                                             │
│  Phase 1: CSV files loaded into Pandas DataFrames           │
│  Phase 4: Azure Cosmos DB for persistence and scale         │
└─────────────────────────────────────────────────────────────┘
```

## Project Structure

```
inventory_intelligence/
├── src/
│   ├── agents/              # Agent orchestration
│   │   └── inventory_agent.py
│   ├── tools/               # Agent tools (functions)
│   │   ├── inventory_tools.py
│   │   └── sales_tools.py
│   ├── models/              # Pydantic schemas
│   │   └── schemas.py
│   └── config/              # Configuration management
│       └── settings.py
├── data/
│   ├── raw/                 # Original CSV files
│   └── processed/           # Cleaned/transformed data
├── app/
│   └── streamlit_demo.py    # Interactive demo interface
├── tests/                   # Test suite
├── notebooks/               # Exploration only
├── requirements.txt
└── README.md
```

## Data Model

### Inventory Data
- Product catalog with current stock levels
- Reorder points and quantities
- Supplier information and lead times
- Unit costs and pricing

### Sales History
- Transaction records over 6 months
- Customer type segmentation (retail, contractor, designer)
- Quantity and revenue per transaction
- Temporal patterns (seasonality, day-of-week trends)

## Setup

1. Navigate to project directory:
```bash
cd projects/inventory_intelligence
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Configure Azure OpenAI credentials:
```bash
# Copy and edit .env file in repository root
# Add your Azure OpenAI endpoint and API key
```

4. Verify data files exist:
```bash
# Should contain inventory.csv and sales_history.csv
ls data/raw/
```

## Usage

### Command Line (Phase 2)
```python
from src.agents.inventory_agent import InventoryAgent

agent = InventoryAgent()
response = agent.query("What products are below reorder point?")
print(response)
```

### Streamlit Interface (Phase 3)
```bash
streamlit run app/streamlit_demo.py
```

## Development Roadmap

### Phase 1: Foundation (Current)
- [x] Project structure
- [ ] Generate synthetic data
- [ ] Build Pydantic schemas
- [ ] Implement data loading utilities
- [ ] Create first tool: get_inventory_status

### Phase 2: Core Agent
- [ ] Set up Azure OpenAI client
- [ ] Implement Semantic Kernel agent
- [ ] Add remaining tools
- [ ] Test agent with sample queries

### Phase 3: Demo Interface
- [ ] Build Streamlit interface
- [ ] Add conversation history
- [ ] Polish for portfolio presentation

### Phase 4: Enhancements
- [ ] Weekly report generation
- [ ] Email automation (Azure Logic Apps/Functions)
- [ ] Azure Cosmos DB integration

## Testing

```bash
# Run all tests
pytest tests/

# Run specific test file
pytest tests/test_tools.py

# Run with coverage
pytest --cov=src tests/
```

## Key Technologies

- **Azure OpenAI**: LLM for natural language understanding and generation
- **Semantic Kernel**: Agent orchestration and tool integration
- **Pydantic**: Data validation and structured outputs
- **Pandas**: Data manipulation and analysis
- **Streamlit**: Interactive demo interface
- **pytest**: Testing framework

## Design Decisions

### Why Semantic Kernel?
- Built by Microsoft specifically for AI agent orchestration
- Native Azure OpenAI integration
- Excellent tool/function calling support
- Production-ready with enterprise features

### Why CSV then Cosmos DB?
- CSV: Quick prototyping and portfolio demonstration
- Cosmos DB: Shows cloud-native architecture knowledge
- Demonstrates migration path from simple to scalable

### Why Synthetic Data?
- Allows public portfolio sharing without privacy concerns
- Controlled data quality for demonstration
- Realistic patterns for meaningful agent testing

## Documentation

- [Architecture Decisions](../../docs/architecture.md)
- [Development Log](../../docs/development_log.md)
- [Lessons Learned](../../docs/lessons_learned.md)

## Author

Rodolfo Lerma Contreras  
Portfolio Project - January 2026
