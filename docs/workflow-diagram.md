# Workflow diagram

```mermaid
flowchart TD
    A[Lead fills in the form] --> B[Clean and check the data]
    B --> C{Is the data valid?}
    C -- Yes --> D[Gemini scores the lead]
    C -- No --> R[Mark as Needs review]
    D --> E{Is the AI answer valid?}
    E -- Yes --> F[Hot, Warm or Cold]
    E -- "No, or the AI failed" --> R
    F --> G[Look up the email in Google Sheets]
    R --> G
    G --> H[Add a new row or update the existing one]
    H --> I[Slack alert with a link to the sheet]
    G -- Sheets failed --> J[Backup alert: full lead sent to Slack]
    H -- Sheets failed --> J
    H -.-> K[Reply draft waits in the sheet for a person]
```

Nothing in the workflow sends a message to the lead.
