# Migration Architect

> Package: `src/migration_architect/`

Migration Architect is an **LLM-powered migration planning tool** that consumes Code Review Graph facts to generate structured task packets for codebase migrations. It supports both deterministic (schema-based) and LLM-backed providers.

## Sub-packages

| Sub-package | Description |
|-------------|-------------|
| `analysis/` | Source-repo analysis — collects facts from CRG |
| `planning/` | Migration plan generation — tree planner, work planner |
| `core/` | Core data models, contracts, validation |
| `app/` | Application layer — CLI, agent runner, runtime |
| `providers/` | LLM provider adapters (OpenAI, deterministic) |

## Features

### 1. Source Repository Analysis
Analyzes a source repository using Code Review Graph to extract:
- Module dependency graph
- API surface (public functions, classes)
- Import relationships
- File structure and organization

### 2. Migration Request Processing
Accepts a structured migration request (JSON) describing:
- Source and target frameworks/languages
- Scope of migration (full, partial)
- Constraints and preferences

### 3. Tree-Based Planning
Generates a hierarchical migration plan:
- **Phase** → **Task Group** → **Task** → **Sub-task**
- Dependency ordering between tasks
- Estimated effort per task

### 4. Work Packet Generation
Produces concrete work packets with:
- File-level change descriptions
- Code transformation instructions
- Test contract specifications
- Validation criteria

### 5. Provider Architecture
Pluggable LLM providers:
- **Deterministic** — rule-based, no LLM needed (for testing)
- **OpenAI** — uses OpenAI API for plan generation
- Extensible for other providers

### 6. Contract-First Design
Every output conforms to strict JSON schemas with validation, ensuring downstream consumers can reliably parse task packets.

## CLI Commands

```bash
# Analyze a source repository
python -m migration_architect analyze \
  --source-repo /path/to/source \
  --artifact-dir /path/to/output

# Generate migration plan
python -m migration_architect plan \
  --source-repo /path/to/source \
  --artifact-dir /path/to/output \
  --migration-request request.json \
  --provider deterministic

# Full pipeline (analyze + plan)
python -m migration_architect run \
  --source-repo /path/to/source \
  --artifact-dir /path/to/output \
  --migration-request request.json
```

## Migration Request Format

```json
{
  "source_framework": "Express.js",
  "target_framework": "FastAPI",
  "scope": "full",
  "constraints": {
    "preserve_api_surface": true,
    "maintain_test_coverage": true
  }
}
```

## Output Structure

```
artifact-dir/
├── analysis/
│   ├── module_graph.json
│   ├── api_surface.json
│   └── dependencies.json
├── plan/
│   ├── migration_plan.json
│   ├── task_tree.json
│   └── work_packets/
│       ├── packet_001.json
│       ├── packet_002.json
│       └── ...
└── validation/
    └── contracts.json
```
