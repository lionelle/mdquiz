```mermaid
flowchart TD
  A([Start: word, seen]) --> B{word in seen?}
  B -->|Yes| C[/Return repeat/]
  B -->|No| D[/Return new/]
```
