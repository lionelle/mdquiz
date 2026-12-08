```mermaid
flowchart TD
  A([Start: word, seen]) --> B{word in seen?}
  B -->|Yes| C[/Return new/]
  B -->|No| D[/Return repeat/]
```
