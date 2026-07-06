``` mermaid
A([Start]) --> B[Items]
   B --> C[Item A]
   B --> D[Item B]
   B --> E[Item C]
    C --> F[/Price A/]
    D --> G[/Price B/]
    E --> H[/PrIce C/]
     F --> I[/Quantity A/]
     G --> J[/Quantity B/]
     H --> K[/Quantity C/]
      I --> L[Total Price A]
      J --> M[Total Price B]
      K --> N[Total Price C]
 O[/Total Bill/]
  L --> O
  M --> O
  N --> O
P([End])
 O --> P
```