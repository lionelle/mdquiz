```mermaid
flowchart TD
  A([Start: prices, item]) --> B["Try: prices[item]"]
  B --> C{KeyError?}
  C -->|Yes| D[/Return Price: value/]
  C -->|No| E[/Return Item not found/]
```
