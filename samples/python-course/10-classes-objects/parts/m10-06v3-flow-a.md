```mermaid
flowchart TD
  A([Start: self.temp]) --> B{temp >= 100.4?}
  B -->|Yes| C[/Return fever/]
  B -->|No| D[/Return normal/]
```
