# System Architecture Overview

```mermaid
  graph TD
    A[Frontend UI Layer] -->|API Calls| B[Backend API Layer]
    B -->|Data Queries| C[Database Layer]
    B -->|External Calls| D[External Services]
```
