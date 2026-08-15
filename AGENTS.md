# DOS Strip — Agent Guide

**DOS Strip** is an open-source autonomous AI penetration testing and vulnerability discovery platform created by **DOS** and **Dikshu**. This file is for AI coding agents that want to **use** DOS Strip or **contribute** to it.

## Using DOS Strip from an agent

Install the agent skills for step-by-step security workflows:

```bash
npx skills add Dikshu143644/DOS-Strip
```

- `penetration-testing-with-strix` — run a headless pentest against code, URLs, domains, or IPs and read results
- `fix-security-vulnerabilities-with-strix` — remediate findings and re-run DOS Strip to verify
- `ci-security-scanning-with-strix` — add PR scanning to CI/CD pipelines

### Running DOS Strip CLI locally:
```bash
# Clone & install
git clone https://github.com/Dikshu143644/DOS-Strip.git
cd DOS-Strip
pip install -e .

# Configure LLM
export DOS_LLM="openai/gpt-4o"
export LLM_API_KEY="<key>"

# Run headless scan
dos-strip -n -t ./ --scan-mode quick --max-budget 10
```

- **Exit codes (headless):** `0` clean, `1` fatal error, `2` vulnerabilities found.
- **Artifacts in `strix_runs/<run-name>/`:** `penetration_test_report.md`, `vulnerabilities/*.md`, `vulnerabilities.json`, `findings.sarif` (SARIF 2.1.0), `run.json`.

## Contributing to this repo

- Python 3.12+, managed with `uv` or `pip`.
- Run checks: `make check-all` (ruff, mypy, bandit).
- Tests: `uv run pytest` or `pytest`.
- Run from source: `uv run dos-strip --target <target>`.
- Layout: `strix/agents` (agent graph + prompts), `strix/tools` (proxy, browser, terminal, scanners), `strix/runtime` (Docker sandbox), `strix/report` (findings, SARIF), `strix/skills` (agent playbooks), `strix/interface` (CLI/TUI/Viewer), `containers/` (sandbox image).
