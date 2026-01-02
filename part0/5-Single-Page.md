```mermaid

sequenceDiagram
  participant B as Browser
  participant S as Server

  Note over B: SPA page requested

  B->>S: GET /new_note_spa
  S-->>B: HTML

  B->>S: GET /main.css
  S-->>B: CSS

  B->>S: GET /spa.js
  S-->>B: JS
  Note over B: Execute JS and build UI

  B->>S: GET /data.json
  S-->>B: JSON notes
  Note over B: Render notes