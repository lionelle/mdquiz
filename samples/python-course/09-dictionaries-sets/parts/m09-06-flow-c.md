```mermaid
flowchart TD
  A([Start: x, seen]) --> B{"len(seen) == 0?"}
  B -->|Yes| C[/Return duplicate/]
  B -->|No| D[/Return unique/]
```
