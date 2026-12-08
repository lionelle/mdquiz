```mermaid
flowchart TD
  A([Start: numbers]) --> B{"len(numbers) == 0?"}
  B -->|Yes| C[/Return not empty/]
  B -->|No| D[/Return empty/]
```
