```mermaid
flowchart TD
  A([Start: n]) --> B[total = 0]
  B --> C[i = 0]
  C --> D{i <= n?}
  D -->|Yes| E[total = total + i]
  E --> F[i = i + 1]
  F --> D
  D -->|No| G[/Return total/]
```
