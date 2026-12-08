```mermaid
flowchart TD
  A([Start: text]) --> B["Try: int(text)"]
  B --> C{ValueError?}
  C -->|Yes| D[/Return Parsed: value/]
  C -->|No| E[/Return Not a number/]
```
