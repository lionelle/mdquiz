```mermaid
flowchart TD
  A([Start: text]) --> B{"len(text) == 0?"}
  B -->|Yes| C[/Return not blank/]
  B -->|No| D[/Return blank/]
```
