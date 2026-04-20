# Features

ATLAS is composed of four independent subsystems that work together to provide a comprehensive LLM code-generation benchmark and code-analysis platform.

## Core Subsystems

### 🤖 [Coding Agent (V3 Benchmark)](coding-agent.md)
The main benchmark runner that evaluates LLM code generation on LiveCodeBench tasks. Features a 5-phase pipeline with constraint extraction, diversity sampling, best-of-K generation, self-test verification, and iterative refinement.

### 📡 [RAG API](rag-api.md)
A FastAPI microservice providing retrieval-augmented generation, pattern caching, adaptive routing, and the Geometric Lens energy-based verification system.

### 🔍 [Code Review Graph](code-review-graph.md)
AST-based static analysis that builds a Neo4j knowledge graph from source code. Supports parsing, search, data-flow analysis, community detection, wiki generation, and MCP server integration.

### 🏗️ [Migration Architect](migration-architect.md)
An LLM-powered migration planning tool that consumes Code Review Graph facts to generate structured task packets for codebase migrations.

## Advanced Components

### 🔬 [Geometric Lens](geometric-lens.md)
Energy-based neural verification using trained PyTorch models to score solution candidates by geometric consistency.

### ⚡ [V3 Pipeline](v3-pipeline.md)
Deep dive into the V3 test-time compute strategies: Plan Search, reASC, Budget Forcing, PR-CoT, Metacognitive monitoring, and more.
