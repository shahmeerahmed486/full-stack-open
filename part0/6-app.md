```mermaid

sequenceDiagram
  participant B as Browser
  participant S as Server

  Note over B: SPA already loaded
  
  B->>S: POST /new_note_spa (JSON)
  S-->>B: 201 {"message":"note created"}

  Note over B: Update notes list without reload