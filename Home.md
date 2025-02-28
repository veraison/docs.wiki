* [AMD SEV](AMD-SEV-integration) analysis


```mermaid
flowchart LR
    subgraph "$$CascadedVerifier_i$$"
    direction TB
    a1["Verifier"]
    a2["Attester"]
    end

    subgraph "$$CascadedVerifier_{i+1}$$"
    direction TB
    b1["RP"]
    b2["Verifier"]
    end

    a1 -->|"$$AAR_i$$"| b1
    a2 -->|"$$CE_i$$"| b2
```