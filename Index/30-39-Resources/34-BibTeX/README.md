# 34-BibTeX

This folder contains BibTeX entries for all vital records and primary source Evidence records imported into the Corpus vault.

## Purpose

Each Evidence record in `31-Evidence/` should have a corresponding BibTeX note in this folder. These BibTeX entries:

- Enable Zotero import and citation management
- Provide standardized citation formats following CMOS 17th Edition
- Link back to the original Evidence records for reference
- Support academic writing and publication workflows

## Workflow

1. **Create Evidence Record** in `31-Evidence/` using appropriate template
2. **Create BibTeX Note** in `34-BibTeX/` using `TPL_BibTeX.md` template
3. **Link Bidirectionally:**
   - BibTeX note links to Evidence record: `links_to_evidence: [[Evidence/Record_Name]]`
   - Evidence record can link to BibTeX note: `bibtex_entry: [[BibTeX/Key_Name]]`

## BibTeX Entry Types

Based on record type, use appropriate BibTeX entry type:

- **Vital Records (Physical):** `@unpublished`
- **Historical Deeds:** `@unpublished`
- **Ancestry/Web Databases:** `@misc`
- **Author-Created Datasets:** `@misc`
- **Other Primary Sources:** See [[05-CMOS_17]] for guidance

## Naming Convention

- **BibTeX Key Format:** `Key_RecordType_Identifier` (e.g., `Key_DeathCert_1920-001`, `Key_Deed_1850-015`)
- **File Name:** Match the BibTeX key (e.g., `Key_DeathCert_1920-001.md`)

## Reference

- [[05-CMOS_17]] - Citation guide with BibTeX templates
- `TPL_BibTeX.md` - Template for creating BibTeX notes

