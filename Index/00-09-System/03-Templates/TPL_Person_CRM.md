---
# === IDENTITY ===
uid: "{{date:YYYYMMDD}}-{{time:HHmm}}"
pid_ark: <% tp.user.minter(tp, "person") %>
dc_type: [[Person]]

# === EXTERNAL IDS ===
dcterms_identifier:
find_a_grave_id:

# === GENEALOGY ===
# (Optional direct links if you don't want to rely solely on SQL)
P107i_member_of: [[Sheet/Family_Group]]
---

# Biography

## 🧬 Life History (Auto-Generated)

```sql
SELECT
  file.link AS Event,
  P4_has_time_span AS Date,
  P7_took_place_at AS Location,
  dc_type AS Type
FROM "30-39-Resources/33-Relations/33.01-Events"
WHERE CONTAINS(P11_had_participant, this.file.link)
ORDER BY Date ASC
```


