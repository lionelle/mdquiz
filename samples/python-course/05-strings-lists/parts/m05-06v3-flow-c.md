```mermaid
flowchart TD
  A([Start: word]) --> B{"len(word) >= 6?"}
  B -->|Yes| C[/Return short/]
  B -->|No| D[/Return long/]
```
