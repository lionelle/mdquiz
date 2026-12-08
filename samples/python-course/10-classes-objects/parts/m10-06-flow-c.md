```mermaid
flowchart TD
  A([Start: self.gpa]) --> B{gpa >= 2.0?}
  B -->|Yes| C[/Return probation/]
  B -->|No| D[/Return good standing/]
```
