```mermaid
flowchart TD
  A([Start: prices, item]) --> B["Try: prices[item]"]
  B --> C{ValueError?}
  C -->|Yes| D[/Return Item not found/]
  C -->|No| E[/Return Price: value/]
```
