# Business AI Agents Portfolio

A collection of AI agent solutions designed for small business operations, demonstrating practical applications of Azure OpenAI and Semantic Kernel for real-world business challenges.

## Purpose

This repository showcases production-ready AI agents built to solve specific business problems. Each project demonstrates:

- **Agentic AI Patterns**: Using Semantic Kernel to orchestrate LLMs with tools and reasoning
- **Azure Integration**: Leveraging Azure OpenAI and cloud services for scalable solutions
- **Software Engineering Best Practices**: Clean architecture, testing, documentation, and maintainability
- **Business Value**: Solving real operational challenges with measurable outcomes

## Projects

### 1. Inventory Intelligence Agent

An AI agent for a small kitchen and flooring materials company that:
- Answers natural language questions about inventory levels
- Provides sales pattern analysis and insights
- Generates reorder recommendations based on stock velocity
- Helps business owners make data-driven inventory decisions

**Status**: In Development  
**Tech Stack**: Python, Azure OpenAI, Semantic Kernel, Pandas, Streamlit  
**Documentation**: [projects/inventory_intelligence/README.md](projects/inventory_intelligence/README.md)

## Repository Structure

```
Business-AI-Agents/
├── projects/              # Individual AI agent projects
│   └── inventory_intelligence/
├── shared/                # Reusable components across projects
│   ├── azure_clients/     # Azure service clients
│   └── utilities/         # Common utilities
├── docs/                  # Repository-level documentation
└── .venv/                 # Python virtual environment
```

## Development Environment

**Python Version**: 3.12.10  
**Virtual Environment**: `.venv` at repository root

### Setup

1. Clone the repository:
```bash
git clone https://github.com/rodolfolermacontreras/Business-AI-Agents.git
cd Business-AI-Agents
```

2. Activate the virtual environment:
```bash
# Windows
.venv\Scripts\activate

# Linux/Mac
source .venv/bin/activate
```

3. Install dependencies for a specific project:
```bash
cd projects/inventory_intelligence
pip install -r requirements.txt
```

4. Configure environment variables:
```bash
cp .env.example .env
# Edit .env with your Azure OpenAI credentials
```

## Development Principles

1. **Documentation First**: All decisions, changes, and learnings are documented
2. **Clean Code**: Type hints, docstrings, and meaningful comments throughout
3. **Test Coverage**: Unit and integration tests for critical functionality
4. **Version Control**: Conventional commits with clear, atomic changes
5. **Environment Isolation**: Always use the virtual environment, never global Python
6. **Azure Best Practices**: Follow Azure Well-Architected Framework guidelines

## Contributing

This is a personal portfolio project, but feedback and suggestions are welcome through GitHub issues.

## License

MIT License - See LICENSE file for details

## Author

Rodolfo Lerma Contreras  
Data Scientist | AI Solutions Developer  
[GitHub](https://github.com/rodolfolermacontreras)

---

**Note**: This repository demonstrates AI agent development for portfolio purposes. Each project includes synthetic data for demonstration and can be adapted for real business use cases.
