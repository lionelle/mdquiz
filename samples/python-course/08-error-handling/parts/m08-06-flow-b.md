```mermaid
flowchart TD
  A([Start: a, b]) --> B[Try: a // b]
  B --> C{ZeroDivisionError?}
  C -->|Yes| D[/Return Result: value/]
  C -->|No| E[/Return Cannot divide by zero/]
```
