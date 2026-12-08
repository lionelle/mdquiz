```mermaid
flowchart TD
  A([Start: code, blocked]) --> B{code in blocked?}
  B -->|Yes| C[/Return blocked/]
  B -->|No| D[/Return allowed/]
```
