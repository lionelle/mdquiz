```mermaid
flowchart TD
  A([Start: age]) --> B{age >= 18?}
  B -->|Yes| C[/Return minor/]
  B -->|No| D[/Return adult/]
```
