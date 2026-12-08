```mermaid
flowchart TD
  A([Start: n, taken]) --> B{n in taken?}
  B -->|Yes| C[/Return used/]
  B -->|No| D[/Return free/]
```
