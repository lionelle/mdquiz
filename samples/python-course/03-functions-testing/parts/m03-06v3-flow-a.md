```mermaid
flowchart TD
  A([Start: temp]) --> B{temp <= 32?}
  B -->|Yes| C[/Return freezing/]
  B -->|No| D[/Return not freezing/]
```
