---
aliases: []
status: Distill
project:
discipline:
  - Humanities/Digital
type: Guide
version: 1.0.0
area:
  - Scholarly
purpose: Provide ready-to-use YAML templates for creating Evidence, Entity, and Relation notes in the Corpus vault using Dublin Core and CIDOC-CRM schemas.
tags:
  - templates
  - corpus
  - dublin-core
  - cidoc-crm
links:
  - [[32-corpus_schema.md]]
imgs: []
created: 2025-01-27
modified: 2025-01-27
uid:
css-classes:
  - guide
---
# Overview

This guide provides ready-to-use YAML templates for creating Evidence, Entity, and Relation notes in the Corpus vault. These templates implement the complete schema architecture documented in [[32-corpus_schema.md]], ensuring consistent property usage and proper linking between notes.

## Purpose

To provide standardized templates that implement the Corpus vault schema, enabling consistent note creation with proper Dublin Core metadata, CIDOC-CRM relationships, and SKOS vocabulary links.

## Objectives

- Provide ready-to-use templates for all major note types
- Ensure proper property structure and naming conventions
- Facilitate correct linking between Evidence, Entity, and Relation notes
- Support automated queries through standardized property names
- Enable RDF/SPARQL export compatibility

## Context

This guide applies when:

- Creating new Evidence, Entity, or Relation notes
- Setting up templates in the `03-Templates` folder
- Implementing the Corpus vault schema
- Creating notes that need to link to other notes in the vault

## Scope

- **Included:** Complete YAML templates for Event, Person, Place, and Evidence notes
- **Included:** P-Code cheat sheet for quick reference
- **Included:** Template usage instructions
- **Excluded:** Schema property definitions (see [[32-corpus_schema.md]])
- **Excluded:** Data import workflows (see [[32-corpus_dc_skos_schema.md]])

# Rules

## Template Usage Guidelines

### Do's

- Always use templates when creating new notes
- Fill in all applicable properties from the schema
- Use ISO 8601 date format (YYYY-MM-DD)
- Link to SKOS concepts using `[[Wikilinks]]`
- Create reciprocal links between Evidence and Event notes

### Don'ts

- Don't modify template structure without updating schema documentation
- Don't skip required properties
- Don't invent data - leave properties blank if not present
- Don't use spaces in property names

# Templates

These templates provide ready-to-use YAML structures for creating Evidence, Entity, and Relation notes. Create these in your `03-Templates` folder.

**Registry Integration:** All templates use the registry system for automated ARK generation. Ensure the registry is set up before using these templates (see [[32-corpus_registry.md]]).

## 1. Template: Event (The Engine)

_File Name:_ `TPL_Event_CRM.md` _Use this for: Births, Deaths, Census Enumerations, Land Transactions._

```yaml
---
# === IDENTITY ===
uid: {{date:YYYYMMDD}}-{{time:HHmm}}
pid_ark: <% tp.user.minter(tp, "event") %>
dc_type: [[EVENT_TYPE]] # Link to SKOS (e.g. [[Event/Death]])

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
```

## 2. Template: Person (The Actor)

_File Name:_ `TPL_Person_CRM.md` _Use this for: Reconstructed People._

```yaml
---
# === IDENTITY ===
uid: {{date:YYYYMMDD}}-{{time:HHmm}}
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
*SQL queries can be added here to automatically show events this person participated in*
```

## 3. Template: Place (The Location)

_File Name:_ `TPL_Place_CRM.md` _Use this for: Cemeteries, Freedom Colonies, specific Plots._

```yaml
---
# === IDENTITY ===
uid: {{date:YYYYMMDD}}-{{time:HHmm}}
pid_ark: <% tp.user.minter(tp, "place") %>
dc_type: [[Place]] # or [[Cemetery]], [[Plot]]

# === SPATIAL HIERARCHY ===
# P89: What is this inside of? (e.g., Plot -> Cemetery -> City)
P89_falls_within: [[Place/Hutto_Texas]]

# P168: Coordinates (Lat, Long)
P168_place_is_defined_by: 
---
# Description
```

## 4. Template: Evidence (The Source)

_File Name:_ `TPL_Evidence_General.md` _Use this for: Documents where you need to link to the Event._

```yaml
---
# === IDENTITY ===
uid: {{date:YYYYMMDD}}-{{time:HHmm}}
pid_ark: <% tp.user.minter(tp, "source") %>
dc_type: [[RECORD_TYPE]] # e.g. [[DETH_TX_STD]]

# === DUBLIN CORE (METADATA) ===
dc_date_primary: 
dc_provenance: 

# === CIDOC-CRM (LINK TO REALITY) ===
# P70: What event does this prove?
P70_documents: [[Event/Name_of_Event]]
---
# Transcription
```

# Registry Integration

All templates use the registry system for automated ARK generation. The `pid_ark` property is automatically populated when you create a note using a template.

## Minter Function Usage

Templates call the minter function using Templater syntax:

- **Evidence/Source:** `<% tp.user.minter(tp, "source") %>`
- **Event:** `<% tp.user.minter(tp, "event") %>`
- **Person:** `<% tp.user.minter(tp, "person") %>`
- **Place:** `<% tp.user.minter(tp, "place") %>`
- **Object:** `<% tp.user.minter(tp, "object") %>`

## Setup Requirements

Before using these templates:

1. **Registry Setup:** Follow setup instructions in [[32-corpus_registry.md]]
2. **Counter File:** Ensure `09-Registry/09.01-Counters.md` exists
3. **Minter Script:** Configure Templater to access `minter.js` (see `Corpus/00-09-System/03-Templates/03-Minter_Setup.md`)
4. **Templater Configuration:** Verify Templater can access the minter function

When you create a note using a template, the minter function will:
- Read the current serial number from the counter file
- Increment the counter for the appropriate type
- Generate a formatted ARK (e.g., `ark:/99999/src/000001`)
- Insert the ARK into the note's `pid_ark` property

# P-Code Cheat Sheet

_Keep this in a note in `00-System/00-Start_Here` for quick reference._

| Code           | Label               | Direction         | Usage                         |
| -------------- | ------------------- | ----------------- | ----------------------------- |
| **P11**  | `had_participant` | Event → Person   | Who was there?                |
| **P7**   | `took_place_at`   | Event → Place    | Where did it happen?          |
| **P4**   | `has_time_span`   | Event → Date     | When did it happen?           |
| **P70**  | `documents`       | Evidence → Event | What proves this?             |
| **P89**  | `falls_within`    | Place → Place    | Hierarchy (Plot in Cemetery). |
| **P107** | `has_member`      | Group → Person   | Who is in the family/org?     |

# Process

## Template Implementation Workflow

1. **Select Appropriate Template**

   - Choose template matching note type (Event, Person, Place, Evidence)
   - Copy template structure to new note
2. **Fill Identity Properties**

   - Set `uid` (unique identifier)
   - Set `pid_ark` (permanent identifier) - **Auto-generated by registry system via template**
   - Set `dc_type` (link to SKOS concept)
3. **Fill Schema Properties**

   - Add all applicable properties from schema documentation
   - Use properties from [[32-corpus_schema.md]] as reference
   - Only include properties for data actually present
4. **Create Links**

   - Link to Entity notes (People, Places) using appropriate properties
   - Link to Event notes using `P70_documents` (Evidence → Event)
   - Create reciprocal links in related notes
5. **Add Content**

   - Add narrative/transcription in markdown body
   - Document observations and analysis
   - Add SQL queries for auto-generated sections if needed

# Reference

## Input

Typical starting point:

- Bulk import using Obsidian Bases
- Per record import using Obsidian Web Clipper
- Template file from `03-Templates` folder
- Source document or information to document
- Related notes to link to

## Output

Expected result:

- Complete note with proper YAML frontmatter
- All applicable properties filled from schema
- Proper links to related notes
- Content in markdown body

# Resources

- [[32-corpus_schema.md]] - Complete schema documentation
- [[32-corpus_registry.md]] - Registry system setup and ARK generation
- [[32-properties.md]] - General property management guide
- [[06-note_creation_and_updating]] - Note creation workflow
- [Dublin Core Metadata Initiative](https://www.dublincore.org/) - Official DC documentation
- [CIDOC-CRM](https://www.cidoc-crm.org/) - Official CRM documentation

# Changelog

- 2025-01-27 - Version 1.0.0 - Initial templates guide created from schema guide
- 2025-01-27 - Version 1.1.0 - Updated all templates to use minter function for ARK generation, added registry integration section, and updated workflow to reflect automated pid_ark generation
