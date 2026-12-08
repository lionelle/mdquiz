```mermaid
flowchart TD
  A([Start: a, b]) --> B[Try: a // b]
  B --> C{TypeError?}
  C -->|Yes| D[/Return Cannot divide by zero/]
  C -->|No| E[/Return Result: value/]
```
