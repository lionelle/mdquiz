```mermaid
flowchart TD
  A([Start: n, taken]) --> B{n in taken?}
  B -->|Yes| C[/Return free/]
  B -->|No| D[/Return used/]
```
