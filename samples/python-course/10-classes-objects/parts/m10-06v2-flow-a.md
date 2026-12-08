```mermaid
flowchart TD
  A([Start: self.hours]) --> B{hours >= 40?}
  B -->|Yes| C[/Return overtime/]
  B -->|No| D[/Return regular/]
```
