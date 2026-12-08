```mermaid
flowchart TD
  A([Start: self.stock]) --> B{stock <= 5?}
  B -->|Yes| C[/Return low stock/]
  B -->|No| D[/Return in stock/]
```
