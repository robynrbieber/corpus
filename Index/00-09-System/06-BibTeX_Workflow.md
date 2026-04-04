# BibTeX Workflow Guide

This guide explains the process of creating BibTeX entries for all vital records and primary source Evidence records in the Corpus vault.

## Purpose

Every Evidence record imported into `31-Evidence/` should have a corresponding BibTeX note in `34-BibTeX/`. This ensures:

- Proper citation management for academic writing
- Zotero import compatibility
- Standardized CMOS 17th Edition citation formats
- Bidirectional linking between Evidence records and citations

## Workflow Steps

### 1. Create Evidence Record

1. Use appropriate Evidence template from `03-Templates/`
2. Fill in all Dublin Core properties
3. Add transcription and notes in body
4. Save the Evidence record

### 2. Create BibTeX Entry

1. **Create new note** in `34-BibTeX/` folder
2. **Use template:** `TPL_BibTeX.md`
3. **Set BibTeX key:** Follow naming convention `Key_RecordType_Identifier`
   - Example: `Key_DeathCert_1920-001` for a 1920 death certificate
   - Example: `Key_Deed_1850-015` for an 1850 deed
4. **Fill BibTeX fields** based on record type (see [[05-CMOS_17]] for templates)
5. **Link to Evidence:** Set `links_to_evidence: [[Evidence/Record_Name]]`
6. **Copy BibTeX code block** for Zotero import

### 3. Link Bidirectionally

1. **In BibTeX note:** Already linked via `links_to_evidence` property
2. **In Evidence note:** Add `bibtex_entry: [[BibTeX/Key_Name]]` property

## BibTeX Entry Types by Record Type

| Record Type | BibTeX Type | Template Reference |
|------------|-------------|-------------------|
| Death Certificate (Physical) | `@unpublished` | [[05-CMOS_17]] - Vital Record (Physical) |
| Birth Certificate (Physical) | `@unpublished` | [[05-CMOS_17]] - Vital Record (Physical) |
| Historical Deed | `@unpublished` | [[05-CMOS_17]] - Historical Deed |
| Ancestry Database | `@misc` | [[05-CMOS_17]] - Ancestry / Web Database |
| FamilySearch Database | `@misc` | [[05-CMOS_17]] - Ancestry / Web Database |
| Fold3 Database | `@misc` | [[05-CMOS_17]] - Ancestry / Web Database |
| Author-Created Dataset | `@misc` | [[05-CMOS_17]] - Author-Created Dataset |
| Census Record | `@misc` | Use Ancestry template if from database |
| Newspaper Article | `@article` | Standard journal article format |

## BibTeX Key Naming Convention

Format: `Key_[RecordType]_[Identifier]`

- **RecordType:** Abbreviated type (e.g., `DeathCert`, `Deed`, `Census`, `Draft`)
- **Identifier:** Date-based or sequential identifier
  - Date-based: `1920-001` (year-sequence)
  - Sequential: `001`, `002`, etc.

Examples:
- `Key_DeathCert_1920-001`
- `Key_Deed_1850-015`
- `Key_Census_1880-ED5-P4`
- `Key_Draft_WW1-123456`

## Required BibTeX Fields by Type

### @unpublished (Vital Records, Deeds)

- `title` - Record title/description
- `date` - Date in YYYY-MM-DD format
- `type` - Record type (e.g., "Death Certificate", "Deed")
- `note` - File number, volume/page, or other citation details
- `location` - Repository location

### @misc (Online Databases)

- `title` - Database collection name
- `howpublished` - "Database with images" or similar
- `publisher` - Repository name (e.g., "Ancestry")
- `url` - Permanent/permalink URL
- `urldate` - Access date in YYYY-MM-DD format
- `note` - Specific record details (card number, etc.)

## Example Workflow

### Example 1: Death Certificate from Physical Archive

**Evidence Record Created:**
- File: `31-Evidence/31.01-Documents/DeathCert_JohnSmith_1920.md`
- Properties: `dc_identifier_file: 12345`, `dc_date_death: 1920-05-12`

**BibTeX Entry Created:**
- File: `34-BibTeX/Key_DeathCert_1920-001.md`
- BibTeX Key: `Key_DeathCert_1920-001`
- Links to: `[[Evidence/DeathCert_JohnSmith_1920]]`

**BibTeX Code:**
```bibtex
@unpublished{Key_DeathCert_1920-001,
  title = {Death Certificate for John Smith},
  date = {1920-05-12},
  type = {Death Certificate},
  note = {File No. 12345, Bureau of Vital Statistics, Richmond, Virginia},
  location = {Richmond, Virginia}
}
```

### Example 2: Ancestry Database Record

**Evidence Record Created:**
- File: `31-Evidence/31.01-Documents/DraftCard_BabeRuth_WW1.md`
- Properties: `dc_provenance: Ancestry.com`, `dc_source_url: http://...`

**BibTeX Entry Created:**
- File: `34-BibTeX/Key_Draft_WW1-Ruth.md`
- BibTeX Key: `Key_Draft_WW1-Ruth`
- Links to: `[[Evidence/DraftCard_BabeRuth_WW1]]`

**BibTeX Code:**
```bibtex
@misc{Key_Draft_WW1-Ruth,
  title = {U.S., World War I Draft Registration Cards, 1917–1918},
  howpublished = {Database with images},
  publisher = {Ancestry},
  url = {http://www.ancestry.com/...},
  urldate = {2023-12-20},
  note = {Card for Babe Ruth, New York City, no. 31}
}
```

## Zotero Import

1. Copy the BibTeX code block from the BibTeX note
2. Save as `.bib` file or paste directly into Zotero
3. Zotero will import the entry with all metadata
4. Use Zotero's "Copy Citation" feature for CMOS formatting

## Quality Checklist

- [ ] BibTeX entry created for every Evidence record
- [ ] BibTeX key follows naming convention
- [ ] All required fields filled based on entry type
- [ ] Bidirectional links established (Evidence ↔ BibTeX)
- [ ] BibTeX code block is valid and complete
- [ ] Date formats use YYYY-MM-DD
- [ ] URLs are permanent/permalinks when available

## References

- [[05-CMOS_17]] - Citation guide with BibTeX templates
- `TPL_BibTeX.md` - Template for BibTeX notes
- `TPL_Evidence_General.md` - Evidence template (includes BibTeX link field)
- `34-BibTeX/README.md` - BibTeX folder documentation

