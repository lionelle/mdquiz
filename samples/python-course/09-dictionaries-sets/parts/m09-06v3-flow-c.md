```mermaid
flowchart TD
  A([Start: n, taken]) --> B{"len(taken) == 0?"}
  B -->|Yes| C[/Return used/]
  B -->|No| D[/Return free/]
```
