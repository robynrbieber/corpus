# 00-Start_Here

This is the root “Start Here” note for the **Corpus** vault. Vale is used with the Cursor AI IDE. 

## What this vault is

- **Purpose**: Store *data* (Evidence, Entities, Relations) in a query-ready way.
- **Three-layer model**:
  - **Dublin Core (`dc_`)**: describes the *document/note* (metadata)
  - **CIDOC-CRM P-Codes (`P##_...`)**: describes the *historical reality* (relationships/events)
  - **SKOS (`skos_`)**: controlled vocabularies (types, categories)

## Key reference (in Corpus)
- [[06-corpus_schema.md]]
- [[06-corpus_templates.md]]
- [[06-corpus_registry.md]]

## System rules (in Corpus)
- `00-09-System/06-Rules/06-corpus_workflow.md`
- `00-09-System/06-Rules/06-template_selection.md`
- `00-09-System/06-Rules/06-minter_and_registry.md`
- `00-09-System/06-Rules/06-bibtex_workflow.md`
- `00-09-System/06-Rules/06-datalog.md`

## Archive policy (Corpus)
- Default archive location: `40-49-Archives/`
- If something needs removal, archive it unless you explicitly request deletion.

## Folder map (high level)

- `00-09-System/`
  - `03-Templates/` (templates + minter setup docs)
  - `04-Vocabularies/` (SKOS concept notes)
  - `09-Registry/` (ARK counters)
- `20-29-Areas/` (views: SQL/DataCore notes)
- `30-39-Resources/`
  - `31-Evidence/` (sources)
  - `32-Entities/` (people/places/objects)
  - `33-Relations/` (events/sheets)

## Data log (major changes)

- Use `20-29-Areas/24-Datalog.md` to track major data/import/schema changes.

## P-Code cheat sheet (core backbone)

- **P11_had_participant**: Event → Person (Who?)
- **P7_took_place_at**: Event → Place (Where?)
- **P4_has_time_span**: Event → Date (When?)
- **P70_documents**: Evidence → Event (What proves it?)
- **P89_falls_within**: Place → Place (Hierarchy)
- **P107_has_current_or_former_member**: Group → Person (Membership)

## Type codes (SKOS-linked)

Use a single `dc_type` value that links to a SKOS concept note. Recommended shape:

- `[BASE]_[VARIANT]_[SCHEMA]` (e.g., `[[CENS_POPU_1900]]`, `[[DETH_TX_STD]]`)


