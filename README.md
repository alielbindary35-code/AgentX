# AgentX

**Intelligent Modular AI Agent for Infrastructure Management**

AgentX is a powerful, modular AI agent designed for autonomous infrastructure management, workflow automation, data processing, and offline operation.

## Features

- 🔧 **Six Specialized Modules**
  - API Module: REST API handling with authentication
  - Excel Module: Data analysis and report generation
  - n8n Module: Workflow creation and automatic fixing
  - Server Module: System diagnostics and monitoring
  - Docker Module: Container orchestration
  - PostgreSQL Module: Database operations and optimization

- 🌐 **Offline-First**: Complete offline capability with preloaded resources
- 🧠 **Self-Learning**: Adaptive learning from feedback and experience
- 🛠️ **Comprehensive CLI**: 50+ commands for complete control
- 🌍 **Bilingual**: Documentation in English and Arabic

## Quick Start

### Installation

```bash
# Install dependencies
pip install -r requirements.txt

# Configure
cp config.yaml.example config.yaml
# Edit config.yaml with your settings
```

### Basic Usage

```bash
# Check agent status
python cli.py status

# Server health check
python cli.py server health

# Docker operations
python cli.py docker ps
python cli.py docker logs container_name

# PostgreSQL operations
python cli.py postgres query "SELECT version();"
python cli.py postgres backup

# n8n workflow
python cli.py n8n create "backup database daily"

# Excel analysis
python cli.py excel analyze data.xlsx
```

## Configuration

Edit `config.yaml` to configure:
- Ollama AI model
- n8n API credentials
- Docker settings
- PostgreSQL connection
- Module preferences

## Project Structure

```
AgentX/
├── agentx_core.py          # Core orchestrator
├── cli.py                  # Command-line interface
├── config.yaml             # Configuration
├── requirements.txt        # Dependencies
├── modules/                # All modules
│   ├── base_module.py
│   ├── api_module.py
│   ├── excel_module.py
│   ├── n8n_module.py
│   ├── server_module.py
│   ├── docker_module.py
│   └── postgresql_module.py
├── offline_resources/      # Offline cache
├── learning/               # Learning system
├── tests/                  # Unit & integration tests
└── docs/                   # Documentation
```

## Documentation

- [Setup Guide](docs/setup_guide.md)
- [Module Reference](docs/module_reference.md)
- [Implementation Plan](IMPLEMENTATION_PLAN.md)

## Development Status

✅ Core framework implemented  
✅ All six modules created  
✅ CLI interface with 50+ commands  
🚧 Learning system (in progress)  
🚧 Offline resource management (in progress)  
📝 Documentation (in progress)

## License

MIT License

## Author

Created for infrastructure automation and intelligent workflow management.
