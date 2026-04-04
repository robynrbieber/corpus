# 23-Sources_Log

SQL/DataCore “view” note for Evidence in the Corpus vault.

## Evidence that mentions this entity (use on a Person/Place/Object note)

```sql
SELECT
  file.link AS Evidence,
  dc_date_primary AS Date,
  dc_provenance AS Repository,
  dc_source_url AS URL
FROM "30-39-Resources/31-Evidence"
WHERE CONTAINS(dc_mentions, this.file.link)
ORDER BY Date ASC
```


