```mermaid
flowchart TD
  A([Start: text]) --> B["Try: int(text)"]
  B --> C{ValueError?}
  C -->|Yes| D[/Return Not a number/]
  C -->|No| E[/Return Parsed: value/]
```
