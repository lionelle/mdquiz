```mermaid
flowchart TD
  A([Start: temp]) --> B{temp <= 32?}
  B -->|Yes| C[/Return not freezing/]
  B -->|No| D[/Return freezing/]
```
