```mermaid
flowchart TD
  A([Start: limit]) --> B[result = 0]
  B --> C[i = 0]
  C --> D{i <= limit?}
  D -->|Yes| E[result = result + i]
  E --> F[i = i + 1]
  F --> D
  D -->|No| G[/Return result/]
```
