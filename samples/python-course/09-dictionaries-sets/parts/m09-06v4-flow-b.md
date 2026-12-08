```mermaid
flowchart TD
  A([Start: code, blocked]) --> B{code in blocked?}
  B -->|Yes| C[/Return allowed/]
  B -->|No| D[/Return blocked/]
```
