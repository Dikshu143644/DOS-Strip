# Contributing to DOS Strip

Thank you for your interest in contributing to **DOS Strip**! This guide will help you get started with development and contributions to the DOS AI Cybersecurity ecosystem.

## 🚀 Development Setup

### Prerequisites

- Python 3.12+
- Docker (running)
- [uv](https://docs.astral.sh/uv/) or pip
- Git

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/Dikshu143644/DOS-Strip.git
   cd DOS-Strip
   ```

2. **Install development dependencies**
   ```bash
   make setup-dev

   # or manually:
   uv sync
   uv run pre-commit install
   ```

3. **Configure your LLM provider**
   ```bash
   export DOS_LLM="openai/gpt-4o"
   export LLM_API_KEY="your-api-key"
   ```

4. **Run DOS Strip in development mode**
   ```bash
   uv run dos-strip --target https://example.com
   ```

## 📚 Contributing Skills

Skills are specialized knowledge packages that enhance agent capabilities. See [strix/skills/README.md](strix/skills/README.md) for detailed guidelines.

### Quick Guide

1. **Choose the right category** (`/vulnerabilities`, `/frameworks`, `/technologies`, etc.)
2. **Create a** `.md` file with your skill content
3. **Follow the skill format** (frontmatter metadata, structured exploitation techniques, defensive recommendations)
4. **Submit a pull request** to [Dikshu143644/DOS-Strip](https://github.com/Dikshu143644/DOS-Strip/pulls)

## 🤝 Community & Support

- **Maintainer**: [Dikshu](https://github.com/Dikshu143644) (`dikshu@dos.ai`)
- **Organization**: [DOS Security](https://github.com/Dikshu143644)
- **Issues**: [GitHub Issues](https://github.com/Dikshu143644/DOS-Strip/issues)
