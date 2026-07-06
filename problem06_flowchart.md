``` mermaid
flowchart TD
A([Start]) --> B[Hourly Rate]
  A --> C[Hours Worked]
  A --> D[Overtime Hours]
  B --> E[/Gross Pay = Hourly Rate X Hours Worked X Overtime Hours/]
   C --> E
   D --> E
   E --> F[Total Gross Pay]
   F --> G([End])
```