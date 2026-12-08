```mermaid
flowchart TD
  A([Start: bound]) --> B[acc = 0]
  B --> C[k = 0]
  C --> D{k <= bound?}
  D -->|Yes| E[acc = acc + k]
  E --> F[k = k + 1]
  F --> D
  D -->|No| G[/Return acc/]
```
