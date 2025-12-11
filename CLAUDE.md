# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Status

Python development environment with debugging tools.

## Environment

- **Python**: 3.14.2
- **Package Manager**: pip 25.3
- **Linter/Formatter**: ruff 0.14.8

## Custom Agents

### Debugger Agent

A systematic debugging agent that performs thorough error analysis and resolution.

**Usage:**
```bash
/debug [describe the error or provide error output]
```

**Methodology:**
1. **Code Analysis**: Explores codebase structure and gathers error context
2. **Root Cause Analysis**: Traces execution flow and identifies the source of errors
3. **Solution Planning**: Develops fix strategy with minimal changes
4. **Iterative Debugging**: Applies fixes and validates until fully resolved
5. **Documentation**: Summarizes root causes and solutions

**Direct Agent Invocation:**
```bash
claude --agent debugger "Help me debug [issue description]"
```

## Development Commands

- **Install packages**: `python -m pip install <package>`
- **Code linting**: `python -m ruff check .`
- **Auto-fix issues**: `python -m ruff check --fix .`
- **Format code**: `python -m ruff format .`
