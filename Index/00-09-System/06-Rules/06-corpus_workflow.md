# Corpus workflow (condensed)

## Purpose

Capture data in a queryable way using the Evidence → Event → Entity graph.

## Core model

- **Evidence** (`30-39-Resources/31-Evidence/`): the *document* (Dublin Core `dc_`).
- **Relations / Events** (`30-39-Resources/33-Relations/33.01-Events/`): the *historical reality* (CIDOC-CRM P-codes).
- **Entities** (`30-39-Resources/32-Entities/`): people, places, objects referenced by events.
- **Vocabularies** (`00-09-System/04-Vocabularies/`): SKOS concepts you link via `dc_type` (and related type fields).

## The “backbone” links (minimum viable graph)

### Event (Relation) note should include

- `P11_had_participant:` → links to Person entity notes
- `P7_took_place_at:` → links to Place entity notes
- `P4_has_time_span:` → ISO date (or best available)
- `P70_documents:` → links to Evidence notes

### Evidence note should include

- `pid_ark:` minted ID
- `dc_type:` SKOS concept link (record type)
- `dc_provenance:` where it came from
- `dc_source_url:` permalinks when possible
- `dc_mentions:` links to entities mentioned
- `P70_documents:` link to the Event this evidence documents (if applicable)
- `bibtex_entry:` link to BibTeX note (for citable records)

## Minimal workflow (recommended)

1. **Create Evidence** using `TPL_Evidence_General.md` (or a more specific Evidence template).
2. **Create Event** using `TPL_Event_CRM.md` (one event per note).
3. **Create/Link Entities** (Person/Place) using `TPL_Person_CRM.md`, `TPL_Place_CRM.md`.
4. **Link everything** (Evidence ↔ Event ↔ Entities).
5. **If citable:** create a BibTeX note in `34-BibTeX/` using `TPL_BibTeX.md` and link it from the Evidence note.


