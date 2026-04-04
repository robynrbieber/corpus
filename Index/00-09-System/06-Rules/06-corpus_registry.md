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
purpose: Document the registry system for PID/ARK tracking and automated identifier generation in the Corpus vault, ensuring unique persistent identifiers for all Evidence, Entity, and Relation notes.
tags:
  - registry
  - ark
  - pid
  - corpus
  - identifiers
links:
  - "[[32-corpus_registry]]"
  - "[[06-corpus_schema]]"
  - "[[06-corpus_workflow]]"
imgs: []
created: 2025-01-27
modified: 2025-01-27
uid:
css-classes:
  - guide
---
# Overview

This guide documents the registry system for managing Persistent Identifiers (PIDs) and Archival Resource Keys (ARKs) in the Corpus vault. The registry ensures that every Evidence, Entity, and Relation note receives a unique, collision-free identifier through automated counter management.

## Purpose
To establish a centralized system for tracking and generating unique ARK identifiers, preventing duplicates and enabling consistent citation across all Corpus vault notes.

## Objectives
- Document the registry architecture and workflow
- Provide setup instructions for the registry system
- Explain ARK structure and NAAN management
- Enable automated identifier generation through templates
- Support future migration from test to production NAAN

## Context
This guide applies when:
- Setting up the Corpus vault registry system
- Creating new Evidence, Entity, or Relation notes
- Understanding how ARKs are generated
- Migrating from test NAAN to production NAAN
- Troubleshooting identifier conflicts

## Scope
- **Included:** Registry system architecture and setup
- **Included:** ARK generation workflow and automation
- **Included:** NAAN management and configuration
- **Included:** Template integration instructions
- **Excluded:** Manual ARK assignment (use registry system)
- **Excluded:** RDF export workflows (see schema guide)

# Rules
## Registry System Principles
1. **Centralized Authority:** All ARK generation flows through the registry counter file
2. **Automated Minting:** Templates automatically generate ARKs via Templater script
3. **Collision Prevention:** Serial numbers ensure uniqueness across all record types
4. **Zero Padding:** 6-digit padding ensures proper lexicographical sorting
5. **NAAN Management:** Single source of truth for Name Assigning Authority Number

## ARK Structure

ARKs follow the standard format: `ark:/{naan}/{shoulder}/{serial}`

- **Protocol:** `ark:/` - Standard ARK prefix
- **NAAN:** 5-digit Name Assigning Authority Number (defaults to `99999` for testing, official NAAN will be added later)
- **Shoulder:** Type prefix indicating record category
  - `src` - Evidence/Source records
  - `evt` - Event records
  - `person` - Person/Entity records
  - `place` - Place/Location records
  - `obj` - Object/Artifact records
- **Serial:** 6-digit zero-padded sequential number (e.g., `000001`, `000002`)

### Example ARKs
- Evidence: `ark:/99999/src/000001`
- Event: `ark:/99999/evt/000042`
- Person: `ark:/99999/person/000105`
- Place: `ark:/99999/place/000030`
- Object: `ark:/99999/obj/000012`

## Guidelines

### Do's
- Always use the registry system for ARK generation
- Keep the counter file in `09-Registry/09.01-Counters.md`
- Use the minter script for automated generation
- Update NAAN when receiving official assignment
- Use 6-digit zero padding for serial numbers

### Don'ts

- Never manually edit counter values (script handles this)
- Don't create ARKs outside the registry system
- Don't skip zero padding (breaks sorting)
- Don't hardcode NAAN in templates (use registry value)

# Registry Methods
The Corpus vault uses **Method 2: The Active Counter** for automated ARK generation. This method provides sequential, collision-free identifiers through **Templater** automation.

## Method 2: The Active Counter (Recommended)
**Best for:** Automated sequential ID generation with zero padding and collision prevention.
**How it works:** Templates call a **Templater** script that reads the current serial number, increments it, updates the registry file, and returns a formatted ARK string.

### Registry Files

The registry system requires two files:
1. **Counter File:** `09-Registry/09.01-Counters.md`
   - Stores NAAN and current serial numbers for each record type
   - Updated automatically by the minter script
   - Should not be edited manually

2. **Minter Script:** `/Users/robynbieber/Obsidian-Vaults/code-files/history-research-writing/corpus-tools/minter.js` (per workspace rule: keep code out of vault folders)
   - Templater JavaScript function for ARK generation
   - Handles counter reading, incrementing, and formatting
   - Called by templates via `<% tp.user.minter(tp, "type") %>`

### Counter File Structure

The `09.01-Counters.md` file will contain:

```yaml
---
naan: 99999
serial_src: 0
serial_evt: 0
serial_person: 0
serial_place: 0
serial_obj: 0
---
# 🛑 🛑 DO NOT EDIT MANUALLY!!! 🛑 🛑
# This file tracks the latest Serial Numbers for the vault.
# The Templater script updates these values automatically.
```

### Minter Script Function

The `minter.js` script provides the `getNextArk()` function that:

1. Reads the counter file (`09.01-Counters.md`)
2. Extracts the current serial number for the specified type
3. Increments the serial number
4. Updates the counter file with the new value
5. Formats and returns the ARK string with zero padding

### Template Integration

Templates call the minter function using Templater syntax:
```yaml
pid_ark: <% tp.user.minter(tp, "source") %>   # for Evidence
pid_ark: <% tp.user.minter(tp, "event") %>     # for Events
pid_ark: <% tp.user.minter(tp, "person") %>    # for People
pid_ark: <% tp.user.minter(tp, "place") %>      # for Places
pid_ark: <% tp.user.minter(tp, "object") %>     # for Objects
```

# Setup Instructions

## Prerequisites

- Obsidian with Templater plugin installed and configured
- Templater script folder configured in Obsidian settings
- Access to create files in `09-Registry/` and `03-Templates/` folders

## Step 1: Create Registry Folder Structure

1. Navigate to `00-09-System/` folder
2. Create `09-Registry/` folder if it doesn't exist
3. This folder will house the counter file and registry documentation

## Step 2: Create Counter File

1. Confirm the counter file exists in the Corpus vault: `Corpus/00-09-System/09-Registry/09.01-Counters.md`
2. Do not edit the counters manually (the minter updates them)
3. Verify the file contains all five serial counters (src, evt, person, place, obj)
4. Confirm NAAN is set to `99999` (or your assigned NAAN if available)

## Step 3: Install Minter Script

1. Configure Templater to use the folder containing the minter script (see `Corpus/00-09-System/03-Templates/03-Minter_Setup.md`)
2. Confirm the script is accessible via `tp.user.minter()`
3. Verify the script is accessible via `tp.user.minter()`

## Step 4: Update Templates

1. Update all Corpus templates to use minter function calls
2. Replace manual ARK strings with `<% tp.user.minter(tp, "type") %>`
3. Test template creation to verify ARK generation works

## Step 5: Verify Setup

1. Create a test note using an updated template
2. Check that `pid_ark` contains a properly formatted ARK
3. Verify the counter file incremented the appropriate serial number
4. Confirm ARK format: `ark:/99999/{shoulder}/000001`

# Workflow

## Creating a New Note with ARK

When you create a new Evidence, Entity, or Relation note:

1. **Select Template:** Choose the appropriate template (Event, Person, Place, Evidence, Object)
2. **Template Executes:** Templater processes the template file
3. **Minter Called:** Template calls `<% tp.user.minter(tp, "type") %>`
4. **Script Runs:**
   - Reads `09.01-Counters.md`
   - Gets current serial for type (e.g., `serial_src: 42`)
   - Increments to next number (`43`)
   - Updates counter file
   - Formats ARK: `ark:/99999/src/000043`
5. **ARK Assigned:** Formatted ARK inserted into note's `pid_ark` property
6. **Note Created:** Note saved with unique, sequential ARK

## Counter File Updates

The minter script automatically updates the counter file:

- **Before:** `serial_src: 42`
- **After:** `serial_src: 43`
- **ARK Generated:** `ark:/99999/src/000043`

The update happens atomically during note creation, ensuring no collisions.

# NAAN Management

## Test NAAN (99999)

The default NAAN `99999` is reserved by the California Digital Library (CDL) for testing. Use this for:

- Local development and testing
- Personal vaults not intended for publication
- Learning the registry system

## Production NAAN

When ready for production or publication:

1. **Register with CDL:** Apply for an official NAAN through the California Digital Library
2. **Update Counter File:** Change `naan: 99999` to your assigned NAAN (e.g., `naan: 60234`)
3. **Global Update:** The minter script will automatically use the new NAAN for all future ARKs
4. **Existing ARKs:** Consider migration strategy for existing notes (see Migration section)

## NAAN in ARK Structure

The NAAN appears in every ARK:

- Test: `ark:/99999/src/000001`
- Production: `ark:/60234/src/000001`

Changing the NAAN in the counter file affects all future ARK generation but does not retroactively change existing ARKs.

# Zero Padding

## Why Zero Padding Matters

Zero padding ensures proper lexicographical sorting:

- **Without padding:** `1, 10, 100, 2, 20` (incorrect order)
- **With padding:** `000001, 000002, 000010, 000020, 000100` (correct order)

This is critical for:
- File system sorting
- Database queries
- Export operations
- Human readability

## Padding Specification

The registry system uses **6-digit zero padding**:

- Serial `1` becomes `000001`
- Serial `42` becomes `000042`
- Serial `105` becomes `000105`
- Serial `999999` is the maximum (supports up to 999,999 items per type)

This provides sufficient capacity for large research projects while maintaining sortability.

# Migration and Maintenance

## Migrating to Production NAAN

When transitioning from test to production NAAN:

1. **Backup Counter File:** Save current `09.01-Counters.md`
2. **Update NAAN:** Change `naan: 99999` to assigned NAAN
3. **Document Change:** Note the migration date and old NAAN
4. **Future ARKs:** All new ARKs will use production NAAN
5. **Existing ARKs:** Decide on migration strategy:
   - Leave existing ARKs unchanged (recommended for stability)
   - Batch update existing notes (requires careful planning)

## Counter File Maintenance

The counter file is automatically maintained by the minter script. Manual intervention is rarely needed, but if required:

1. **Backup First:** Always backup before manual edits
2. **Understand Impact:** Changing serials can cause collisions
3. **Document Changes:** Note why and when manual edits occurred
4. **Verify Uniqueness:** Check for duplicate ARKs after manual changes

## Troubleshooting

### Duplicate ARKs

If duplicate ARKs are detected:

1. Check counter file for inconsistencies
2. Verify minter script is working correctly
3. Review recent template usage
4. Use Dataview queries to find duplicates (see schema guide)

### Counter File Not Found

If the minter script can't find the counter file:

1. Verify file exists at `09-Registry/09.01-Counters.md`
2. Check file path in minter script matches your vault structure
3. Ensure file has proper YAML frontmatter
4. Verify Templater has file system access

### Script Errors

If Templater reports script errors:

1. Check JavaScript syntax in `minter.js`
2. Verify Templater script folder is configured correctly
3. Check Obsidian console for detailed error messages
4. Ensure all required Obsidian APIs are available

# Reference

## Input

Typical starting point:

- New Corpus vault setup
- Need for automated identifier generation
- Template creation requiring ARK assignment
- Migration from manual to automated system

## Output

Expected result:

- Functional registry system with counter file
- Minter script installed and working
- Templates generating unique ARKs automatically
- No identifier collisions across vault
- Ready for production NAAN assignment

## Registry Files Reference

| File | Location | Purpose |
|------|----------|---------|
| `09.01-Counters.md` | `09-Registry/` | Stores NAAN and serial counters |
| `minter.js` | `code-files/history-research-writing/corpus-tools/` | Templater script for ARK generation |
| Counter setup note | `Corpus/00-09-System/03-Templates/03-Minter_Setup.md` | How to configure Templater + counters |

# Resources

- [[32-corpus_schema.md]] - Complete schema documentation including `pid_ark` property
- [[32-corpus_templates.md]] - Template examples using minter function
- [ARK Specification](https://arks.org/) - Official ARK specification documentation
- [California Digital Library NAAN Registry](https://n2t.net/e/ark_ids.html) - NAAN registration information

# Changelog

- 2025-01-27 - Version 1.0.0 - Initial registry process guide created
