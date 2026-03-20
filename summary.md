# Experiment summary: demo_forward_compat

- Tasks: 2
- Generations: 6
- Executions: 10
- Base version: legacy
- Compare versions: modern

## Exec@1

| Mode | legacy | modern |
|---|---|---|
| rag_docs | 1.000 | 1.000 |
| rewrite_baseline | n/a | 1.000 |
| vanilla | 1.000 | 1.000 |

## Pass@1

| Mode | legacy | modern |
|---|---|---|
| rag_docs | 1.000 | 1.000 |
| rewrite_baseline | n/a | 1.000 |
| vanilla | 1.000 | 0.000 |

## Drift break rate

| Mode | Target version | Drift break rate |
|---|---|---|
| rag_docs | modern | 0.000 |
| vanilla | modern | 1.000 |

## RAG gain

| Target version | RAG gain |
|---|---|
| modern | 1.000 |

## Rewrite repair rate

| Target version | Repair rate |
|---|---|
| modern | 1.000 |

## Failure taxonomy

### rag_docs

- **legacy**: {}
- **modern**: {}

### rewrite_baseline

- **legacy**: {}
- **modern**: {}

### vanilla

- **legacy**: {}
- **modern**: {"missing_or_renamed_symbol": 2}
