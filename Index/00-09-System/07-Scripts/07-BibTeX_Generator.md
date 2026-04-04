# 07-BibTeX Generator Script
This script automatically generates BibTeX entries from Corpus Evidence records for Zotero import and citation management.

## Purpose
The `generate_bibtex.py` script reads Evidence markdown files from the Corpus vault and generates:

- **BibTeX entries** (`.bib` files) for direct Zotero import
- **Markdown notes** (`.md` files) for Obsidian organization and linking
- **Both** formats simultaneously

## Where the Script Lives
Per workspace rule (no code files inside Obsidian vaults), the script is stored here:
- `/Users/robynbieber/Obsidian-Vaults/code-files/history-research-writing/corpus-tools/generate_bibtex.py`

## Prerequisites
- Python 3.6+
- PyYAML library: `pip install pyyaml`

## Usage

### Single File Processing
```bash
# Generate both .bib and .md files
python generate_bibtex.py "Corpus/30-39-Resources/31-Evidence/31.01-Documents/DeathCert_JohnSmith.md"

# Generate only .bib file for Zotero import
python generate_bibtex.py "Corpus/30-39-Resources/31-Evidence/31.01-Documents/DeathCert_JohnSmith.md" --output-type bib

# Generate only markdown note
python generate_bibtex.py "Corpus/30-39-Resources/31-Evidence/31.01-Documents/DeathCert_JohnSmith.md" --output-type markdown
```

### Batch Processing
```bash
# Process all Evidence files in a folder
python generate_bibtex.py "Corpus/30-39-Resources/31-Evidence" --batch --output-type bib

# Process all files and output to specific directory
python generate_bibtex.py "Corpus/30-39-Resources/31-Evidence" --batch --output-dir "Corpus/30-39-Resources/34-BibTeX"
```

## How It Works
1. **Reads Evidence File:** Parses YAML frontmatter from Evidence markdown file
2. **Extracts Metadata:** Pulls Dublin Core properties (dates, provenance, identifiers, etc.)
3. **Determines BibTeX Type:**
   - `@unpublished` for physical records (death certs, deeds, etc.)
   - `@misc` for online databases (Ancestry, FamilySearch, Fold3)
4. **Generates BibTeX Key:** Creates unique key following convention `Key_RecordType_Year-Identifier`
5. **Builds BibTeX Entry:** Formats entry according to CMOS 17th Edition standards
6. **Outputs Files:** Creates `.bib` file (for Zotero) and/or `.md` file (for Obsidian)

## BibTeX Entry Types
The script automatically determines the BibTeX entry type based on Evidence record properties:

| Record Type | BibTeX Type | Detection Logic |
|------------|-------------|----------------|
| Death Certificate (Physical) | `@unpublished` | `dc_type` contains "deth" |
| Birth Certificate (Physical) | `@unpublished` | `dc_type` contains "brth" |
| Historical Deed | `@unpublished` | `dc_type` contains "deed" |
| Ancestry Database | `@misc` | `dc_provenance` contains "ancestry" |
| FamilySearch Database | `@misc` | `dc_provenance` contains "familysearch" |
| Fold3 Database | `@misc` | `dc_provenance` contains "fold3" |

## Output Files

### .bib File (Zotero Import)
The `.bib` file contains only the BibTeX entry code block:

```bibtex
@unpublished{Key_DeathCert_1920-001,
  title = {Death Certificate for John Smith},
  date = {1920-05-12},
  type = {Death Certificate},
  note = {File No. 12345, Bureau of Vital Statistics, Richmond, Virginia},
  location = {Richmond, Virginia}
}
```

This file can be directly imported into Zotero via File → Import → BibTeX.
### .md File (Obsidian Note)

The markdown file includes:
- YAML frontmatter with BibTeX metadata
- BibTeX code block
- Link back to Evidence record
- Reference to citation guide

## Workflow Integration
1. **Create Evidence Record** using template in `31-Evidence/`
2. **Run Script** to generate BibTeX entry:
   ```bash
   python generate_bibtex.py "path/to/Evidence/record.md" --output-type both
   ```
3. **Import to Zotero:** Open `.bib` file in Zotero (File → Import)
4. **Link in Obsidian:** The `.md` file is automatically created with bidirectional links

## BibTeX Key Generation
Keys follow the pattern: `Key_[RecordType]_[Year]-[Identifier]`

Examples:
- `Key_DeathCert_1920-001` - Death certificate from 1920
- `Key_Deed_1850-015` - Deed from 1850
- `Key_CENS_POPU_1900_1880-ED5` - Census record

The script extracts:
- **RecordType** from `dc_type` property
- **Year** from `dc_date_primary`, `dc_date_death`, or `dc_date_birth`
- **Identifier** from `dc_identifier_file` or `uid`

## Troubleshooting

### Error: "No metadata found"
- Ensure Evidence file has YAML frontmatter between `---` markers
- Check that YAML is valid (no syntax errors)

### Error: "ModuleNotFoundError: No module named 'yaml'"
- Install PyYAML: `pip install pyyaml`

### BibTeX key conflicts
- Script uses existing `bibtex_key` if present in Evidence metadata
- Otherwise generates key from record properties
- Manually set `bibtex_key` in Evidence file to override

## References
- [[06-BibTeX_Workflow]] - Complete workflow guide for BibTeX entries
- [[05-CMOS_17]] - Citation format reference and BibTeX templates
- `TPL_BibTeX.md` - Manual BibTeX note template







