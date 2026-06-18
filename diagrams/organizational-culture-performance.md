```mermaid
graph TD
    %% Define Variables (Nodes)
    X[Organizational Culture (Budaya Organisasi)]
    Y[Performance (Kinerja Karyawan ASN)]

    %% Define Intermediate States mentioned in the literature
    I1[High Commitment (Komitmen Tinggi)]
    I2[Low Commitment (Komitmen Rendah)]

    %% Main Direct Relationship based on CONCLUSION
    X -- "Significantly Effects (Significant Influence)<br/>(H1 - Supported)" --> Y

    %% Secondary paths based on literature (Riani, Wibowo, Robbins)
    %% Note: These are paths of reasoning, not necessarily additional statistical variables in this specific study, but part of the general model of how culture works.
    subgraph "Paths from Literature (Theoretically Supported)"
    X -. "Strong Culture" .-> I1
    X -. "Weak Culture" .-> I2
    I1 -- "High Org. Performance" --> Y
    I2 -- "Lower Org. Performance" --> Y
    end

    %% Specific Statistical Data Point
    %% This adds empirical support to the H1 relationship
    Note[Data from CONCLUSION:<br/>R² = 0.266 (26.6% Contribution to Performance)<br/>Significant effect confirmed.]

    %% Style nodes
    style X fill:#f9f,stroke:#333,stroke-width:2px,color:black;
    style Y fill:#ccf,stroke:#333,stroke-width:2px,color:black;
    style I1 fill:#bbf,stroke:#333,stroke-dasharray: 5 5,color:black;
    style I2 fill:#ebb,stroke:#333,stroke-dasharray: 5 5,color:black;

    %% Connect note to the main relation
    X-- "R² = 26.6%" -->Y
    Note --- X
    Note --- Y
```
