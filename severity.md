### 3. **Escalation & Issue Response Flow**
```mermaid
graph LR
    A[Issue Detected] --> B{Severity?}
    B -->|Critical/Blocker| C[STOP. Notify Raj/John + Event Manager]
    B -->|Minor/Expected| D[Log & continue per runbook]
    C --> E[Convene war room <15 min]
    E --> F{Resolve in window?}
    F -->|Yes| G[Document workaround, proceed]
    F -->|No| H[Rollback + Post-Mortem scheduled]
    H --> I[Update stakeholders within 30 min]
```

> ⚠️ **Never** create emergency tickets mid-window without Raj/John + CAB alignment.
