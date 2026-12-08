```mermaid
flowchart TD
  A([Start: items]) --> B["Try: items[0]"]
  B --> C{IndexError?}
  C -->|Yes| D[/Return First: value/]
  C -->|No| E[/Return List is empty/]
```
