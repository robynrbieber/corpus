---
# === IDENTITY ===
uid: "{{date:YYYYMMDD}}-{{time:HHmm}}"
pid_ark: <% tp.user.minter(tp, "event") %>
dc_type: [[EVENT_TYPE]] # Link to SKOS (e.g., [[EVENT_DEATH]])

# === CIDOC-CRM (THE GRAPH) ===
# P11: Who was there? (Links to Person)
P11_had_participant:

# P7: Where did it happen? (Links to Place)
P7_took_place_at:

# P4: When? (ISO Date)
P4_has_time_span:

# P70: What proves this? (Links to Evidence)
P70_documents:
---

# Narrative
*Write your analysis of the event here.*


