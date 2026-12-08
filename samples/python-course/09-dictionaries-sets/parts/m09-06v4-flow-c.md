```mermaid
flowchart TD
  A([Start: code, blocked]) --> B{"len(blocked) == 0?"}
  B -->|Yes| C[/Return blocked/]
  B -->|No| D[/Return allowed/]
```
