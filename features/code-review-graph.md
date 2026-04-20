# Code Review Graph (CRG)

> Package: `src/code_review_graph/`

The Code Review Graph is an **AST-based static analysis** system that builds a Neo4j knowledge graph from source code. It provides parsing, search, data-flow analysis, community detection, wiki generation, and an MCP server for IDE integration.

## Key Modules

| Module | Description |
|--------|-------------|
| `cli.py` | CLI entry point (`python -m code_review_graph`) |
| `main.py` | High-level orchestrator |
| `parser.py` | Multi-language AST parser (Python, TypeScript, JavaScript) |
| `graph.py` | Neo4j graph construction and queries |
| `build.py` | Full graph build pipeline |
| `search.py` | Semantic and structural code search |
| `flows.py` | Data-flow analysis (def-use chains) |
| `communities.py` | Louvain community detection on the code graph |
| `changes.py` | Git diff → affected node tracking |
| `incremental.py` | Incremental graph updates (only changed files) |
| `wiki.py` | Auto-generated wiki documentation from graph |
| `wiki_projection.py` | Wiki graph projections |
| `prompts.py` | LLM prompt templates for code analysis |
| `runtime.py` | Runtime environment detection |
| `constants.py` | Shared constants |
| `migrations.py` | Neo4j schema migrations |
| `tsconfig_resolver.py` | TypeScript `tsconfig.json` path resolution |

## Features

### 1. Multi-Language AST Parsing
Parses Python, TypeScript, and JavaScript source files into a unified AST representation. Extracts:
- Functions, classes, methods
- Imports and dependencies
- Call relationships
- Type annotations

### 2. Neo4j Knowledge Graph
Builds a property graph in Neo4j with nodes for files, functions, classes, and modules, connected by edges for calls, imports, inheritance, and data flow.

### 3. Semantic Code Search
Full-text and structural search across the graph:
- Find all callers of a function
- Trace import chains
- Identify unused code

### 4. Community Detection
Uses Louvain algorithm to detect cohesive modules in the codebase, useful for understanding architecture and planning refactors.

### 5. Data-Flow Analysis
Tracks data flow through function parameters, return values, and assignments to identify how data moves through the system.

### 6. Incremental Updates
Watches for Git changes and updates only affected nodes, keeping the graph in sync without full rebuilds.

### 7. Wiki Generation
Automatically generates Markdown documentation pages from the graph, one page per module/class.

### 8. MCP Server
Exposes CRG capabilities as an MCP (Model Context Protocol) server for IDE integration.

## CLI Commands

```bash
# Build full graph
python -m code_review_graph build --repo /path/to/repo

# Check graph status
python -m code_review_graph status --repo /path/to/repo

# Search the graph
python -m code_review_graph search --repo /path/to/repo --query "function_name"

# Generate wiki
python -m code_review_graph wiki --repo /path/to/repo

# Incremental update
python -m code_review_graph incremental --repo /path/to/repo

# Detect communities
python -m code_review_graph communities --repo /path/to/repo
```

## Eval Framework

The `eval/` sub-package provides a benchmark evaluation framework:

| Module | Description |
|--------|-------------|
| `runner.py` | Evaluation runner |
| `scorer.py` | Scoring metrics |
| `reporter.py` | Results reporting |
| `benchmarks/` | Benchmark datasets |
| `configs/` | Evaluation configurations |

## Tools (MCP)

The `tools/` sub-package exposes CRG as MCP tools for IDE agents:
- Graph queries
- Code search
- Impact analysis

## Configuration

CRG uses a `.code-review-graphignore` file (similar to `.gitignore`) to exclude files from analysis.
