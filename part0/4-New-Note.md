```mermaid

sequenceDiagram
    participant B as Browser
    participant S as Server

    Note over B: Notes page already loaded

    B->>S: POST /new_note (form)
    S-->>B: 302 redirect to /notes
    Note over B,S: Browser follows redirect

    B->>S: GET /notes
    S-->>B: HTML

    B->>S: GET /main.css
    S-->>B: CSS

    B->>S: GET /main.js
    S-->>B: JS
    Note over B: Executes JS

    B->>S: GET /data.json
    S-->>B: JSON notes
    Note over B: Render notes