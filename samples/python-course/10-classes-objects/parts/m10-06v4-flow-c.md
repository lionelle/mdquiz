```mermaid
flowchart TD
  A([Start: self.stock]) --> B{stock <= 5?}
  B -->|Yes| C[/Return in stock/]
  B -->|No| D[/Return low stock/]
```
