```mermaid
flowchart TD
  A([Start: self.temp]) --> B{temp >= 100.4?}
  B -->|Yes| C[/Return normal/]
  B -->|No| D[/Return fever/]
```
