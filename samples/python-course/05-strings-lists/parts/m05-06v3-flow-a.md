```mermaid
flowchart TD
  A([Start: word]) --> B{"len(word) >= 6?"}
  B -->|Yes| C[/Return long/]
  B -->|No| D[/Return short/]
```
