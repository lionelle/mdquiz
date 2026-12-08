```mermaid
flowchart TD
  A([Start: x, seen]) --> B{x in seen?}
  B -->|Yes| C[/Return duplicate/]
  B -->|No| D[/Return unique/]
```
