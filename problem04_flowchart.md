``` mermaid
flowchart TD
  A([Start]) --> B[Scores]
    B --> C[/Quiz 1/]
    B --> D[/Quiz 2/]
    B --> E[/Quiz 3/]
  F[Total Score ÷ 3]
    C --> F
    D --> F
    E --> F
    F --> G[/Average/]
    G --> H([End])
```