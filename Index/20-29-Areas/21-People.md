# 21-People_Base

SQL/DataCore “view” note for People in the Corpus vault.

## Events involving this person (use on a Person note)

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


