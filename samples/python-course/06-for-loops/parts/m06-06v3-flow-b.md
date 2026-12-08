```mermaid
flowchart TD
  A([Start: count]) --> B[sum_val = 0]
  B --> C[j = 0]
  C --> D{j <= count?}
  D -->|Yes| E[sum_val = sum_val + j]
  E --> F[j = j + 1]
  F --> D
  D -->|No| G[/Return sum_val/]
```
