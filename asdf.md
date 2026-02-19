```mermaid
graph LR
    User((User)) -->|HTTPS| CA[Google Cloud Armor]
    CA -->|Filtered Traffic| GLB[Global HTTP(S) Load Balancer]
    GLB -->|URL Map Routing| BS1[Backend Service: Frontend]
    GLB -->|URL Map Routing| BS2[Backend Service: Auth]
    GLB -->|URL Map Routing| BS3[Backend Service: MCP]
    BS1 --> VM_Group1[VMs: Frontend]
    BS2 --> VM_Group2[VMs: Auth]
    BS3 --> VM_Group3[VMs: MCP]
```