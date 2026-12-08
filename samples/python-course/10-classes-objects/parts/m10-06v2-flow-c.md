```mermaid
flowchart TD
  A([Start: self.hours]) --> B{hours >= 40?}
  B -->|Yes| C[/Return regular/]
  B -->|No| D[/Return overtime/]
```
