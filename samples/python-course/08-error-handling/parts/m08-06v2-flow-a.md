```mermaid
flowchart TD
  A([Start: items]) --> B["Try: items[0]"]
  B --> C{IndexError?}
  C -->|Yes| D[/Return List is empty/]
  C -->|No| E[/Return First: value/]
```
