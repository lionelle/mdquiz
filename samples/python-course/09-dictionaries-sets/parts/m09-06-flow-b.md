```mermaid
flowchart TD
  A([Start: x, seen]) --> B{x in seen?}
  B -->|Yes| C[/Return unique/]
  B -->|No| D[/Return duplicate/]
```
