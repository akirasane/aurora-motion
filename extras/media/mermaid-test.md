# Mermaid test

```mermaid
flowchart LR
  A[Edit] --> B{Tests pass?}
  B -->|yes| C[Ship]
  B -.->|no| A
```

```mermaid
sequenceDiagram
  User->>Editor: open file
  Editor-->>User: Aurora colors
  Note over Editor: effects running
```
