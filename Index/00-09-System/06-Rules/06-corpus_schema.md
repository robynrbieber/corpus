---
aliases: []
status: Distill
project:
discipline:
  - Humanities/Digital
type: Guide
version: 1.2.0
area:
  - Scholarly
purpose: Document the complete schema for Corpus vault including Dublin Core (DC) properties, CIDOC-CRM P-Codes, and SKOS vocabulary structure for Evidence, Entity, and Relation notes.
tags:
  - schema
  - dublin-core
  - cidoc-crm
  - skos
  - corpus
links:
imgs: []
created: 2025-12-17-2:59:55
modified: 2025-12-17-37:01
uid:
css-classes:
  - guide
---
# Overview

This guide documents the complete schema architecture for the Corpus vault, providing a comprehensive reference for all Dublin Core (DC) properties, CIDOC-CRM P-Codes, and SKOS vocabulary elements used across Evidence (32), Entity (31), and Relation (33) notes.

## Purpose

To establish a single source of truth for all property definitions, data types, syntax conventions, and usage patterns across the Corpus vault's three-layer metadata system: Dublin Core for document metadata, CIDOC-CRM for historical relationships, and SKOS for controlled vocabularies.

## Objectives

- Provide complete property reference for Evidence, Entity, and Relation notes
- Document Dublin Core property mappings for all record types
- Define CIDOC-CRM P-Code usage and relationships
- Establish SKOS vocabulary structure and hierarchy
- Enable consistent schema implementation across all notes
- Support SQL/DataCore queries with standardized property names

## Context

This guide applies when:
- Creating new Evidence, Entity, or Relation notes
- Implementing templates with property definitions
- Writing SQL queries against the Corpus vault
- Exporting data to RDF/SPARQL formats
- Understanding the relationship between DC, CRM, and SKOS layers

## Scope
- **Included:** All DC properties (standard, extended, custom)
- **Included:** All CIDOC-CRM P-Codes used in the vault
- **Included:** SKOS vocabulary structure and properties
- **Included:** Record type codes and naming conventions
- **Included:** Data type specifications and syntax examples
- **Excluded:** Template file creation (see [[06-template_selection]])
- **Excluded:** Note creation workflow (see [[06-note_creation_and_updating]])

# Rules

## Schema Architecture Principles

### Three-Layer System
1. **Dublin Core (DC):** Describes the document/note itself (metadata)
2. **CIDOC-CRM (CRM):** Describes historical reality (events, relationships)
3. **SKOS:** Organizes controlled vocabularies (types, categories)

### Property Naming Conventions
- **DC Properties:** All prefixed with `dc_` (e.g., `dc_title`, `dc_date_primary`)
- **CRM Properties:** Use official P-Codes with underscores (e.g., `P11_had_participant`)
- **SKOS Properties:** Prefixed with `skos_` (e.g., `skos_prefLabel`, `skos_broader`)
- **System Properties:** No prefix (e.g., `uid`, `pid_ark`)

### Type Code System
- **Format:** `[BASE]_[VARIANT]_[SCHEMA]` (e.g., `CENS_POPU_1900`)
- **Base Code:** 4-character identifier (e.g., `CENS`, `DETH`, `BRTH`)
- **Variant:** Subtype identifier (e.g., `POPU`, `AGRI`, `STD`, `DEL`)
- **Schema:** Year or specific form identifier (e.g., `1900`, `TX1903`)

## Guidelines

### Do's
- Always use `dc_` prefix for all Dublin Core properties
- Use official CIDOC-CRM P-Codes for CRM relationships
- Link `dc_type` to SKOS concept notes using `[[Wikilinks]]`
- Use ISO 8601 date format (YYYY-MM-DD) for all date properties
- Keep property names consistent across all record types
- Use reusable properties (e.g., `dc_date_primary`) rather than record-specific ones

### Don'ts
- Never invent data - leave properties blank if form field is empty
- Don't use record type names in property keys (use `dc_type` value instead)
- Don't mix property prefixes (keep DC, CRM, SKOS separate)
- Don't use spaces or special characters in property names
- Don't create record-specific properties when reusable ones exist

### Edge Cases
- **BCE Dates:** Quote negative years: `"-0044-01-01"`
- **Empty Values:** Use `[]` for empty arrays, omit properties if truly empty
- **Complex Locations:** Use `[[Place/Link]]` format for hierarchical places
- **Multiple Participants:** Use list format: `[[Person/John]], [[Person/Jane]]`

# Schema Reference

## Global Header Properties
Every Evidence note starts with these core properties that identify and locate the document.

| Item              | Framework   | Usage              | Objective                                       | Datatype | Syntax                       | Analogy                | Other                                   |
| ----------------- | ----------- | ------------------ | ----------------------------------------------- | -------- | ---------------------------- | ---------------------- | --------------------------------------- |
| `uid`           | System      | All Evidence notes | Stable internal identifier for database queries | Text     | `20241026-001`             | Social Security Number | Unique per note, never changes          |
| `pid_ark`       | System      | All Evidence notes | Permanent citation link (ARK identifier)        | Text     | `ark:/99999/src/000001`   | Library call number    | Persistent identifier for citations. Auto-generated via registry system (see [[32-corpus_registry.md]]) |
| `dc_type`       | DC + SKOS   | All Evidence notes | Links to SKOS definition of record type         | Link     | `[[DETH_TX_STD]]`          | Book category label    | Must link to SKOS concept note          |
| `dc_format`     | DC          | All Evidence notes | Physical format of digital file                 | Text     | `application/pdf`          | File extension         | MIME type format                        |
| `dc_provenance` | DC          | All Evidence notes | Repository or source where record was obtained  | Text     | `Ancestry.com`             | Library name           | Where you found/downloaded it           |
| `dc_source_url` | DC Extended | All Evidence notes | Direct URL link to the record                   | URL      | `https://ancestry.com/...` | Web bookmark           | Use permanent/permalinks when available |
| `dc_mentions`   | DC Extended | All Evidence notes | Links to People/Entities mentioned in record    | List     | `[[Person/John Doe]]`      | Index entry            | Can be multiple people                  |

## Death Certificate Properties

Properties specific to death certificate records (Texas Standard format).

| Item                   | Framework   | Usage              | Objective                                  | Datatype | Syntax                                   | Analogy             | Other                    |
| ---------------------- | ----------- | ------------------ | ------------------------------------------ | -------- | ---------------------------------------- | ------------------- | ------------------------ |
| `dc_identifier_file` | DC Custom   | Death certificates | State File Number (crucial for citations)  | Text     | `12345`                                | Case number         | Top right corner of form |
| `dc_date_death`      | DC Extended | Death certificates | Exact date of death as recorded            | Date     | `1918-11-12`                           | Event timestamp     | Primary event date       |
| `dc_spatial_death`   | DC Extended | Death certificates | Place where death occurred                 | Link     | `[[Place/Hutto_TX]]`                   | Event location      | City/County link         |
| `dc_cause_death`     | DC Custom   | Death certificates | Medical cause or condition                 | Text     | `Influenza`                            | Diagnosis           | As written on form       |
| `dc_informant`       | DC Custom   | Death certificates | Person who provided information            | Link     | `[[Person/Jane Doe]]`                  | Witness             | Often a relative         |
| `dc_spatial_burial`  | DC Extended | Death certificates | Location of burial (crucial for genealogy) | Link     | `[[Site/Shiloh Cemetery]]`             | Final resting place | Links to Site/Place note |
| `dc_undertaker`      | DC Custom   | Death certificates | Funeral home or undertaker name            | Text     | `W.H. Smith Funeral Home`              | Service provider    | Helps trace records      |
| `dc_parents`         | DC Custom   | Death certificates | Parents of deceased                        | List     | `[[Person/Father]], [[Person/Mother]]` | Family tree         | Both parents if known    |

## Census Record Properties

Properties for population and agricultural census records (superset model covering 1870-1950).

| Item                   | Framework | Usage                      | Objective                                     | Datatype | Syntax                         | Analogy          | Other                          |
| ---------------------- | --------- | -------------------------- | --------------------------------------------- | -------- | ------------------------------ | ---------------- | ------------------------------ |
| `dc_census_year`     | DC Custom | Census records             | Year of census enumeration                    | Number   | `1880`                       | Publication year | Year of census                 |
| `dc_census_dist`     | DC Custom | Census records             | Enumeration District number (vital for 1880+) | Text     | `ED 5`                       | Zip code         | Locates specific area          |
| `dc_census_page`     | DC Custom | Census records             | Sheet or page number                          | Text     | `Sheet 4B`                   | Page number      | Citation component             |
| `dc_census_dwelling` | DC Custom | Census records             | House number in visitation order              | Number   | `12`                         | House address    | Dwelling sequence              |
| `dc_census_family`   | DC Custom | Census records             | Family number within dwelling                 | Number   | `3`                          | Apartment number | Multiple families per dwelling |
| `dc_census_role`     | DC Custom | Census records             | Relationship to head of household             | Text     | `Head`, `Wife`, `Lodger` | Job title        | Household position             |
| `dc_census_race`     | DC Custom | Census records             | Racial designation on form                    | Text     | `B`, `Mu`, `W`           | Category code    | Historical terminology         |
| `dc_census_job`      | DC Custom | Census records             | Occupation listed                             | Text     | `Farmer`, `Laundress`      | Job description  | As written                     |
| `dc_census_home`     | DC Custom | Census records (1900+)     | Owned or rented status                        | Text     | `Owned`, `Rented`          | Property status  | O or R on form                 |
| `dc_census_literacy` | DC Custom | Census records (1870-1930) | Literacy status                               | Text     | `Cannot read/write`          | Education level  | Historical data                |

## Property Record (Deed) Properties

Properties for land ownership records, deeds, and property transactions.

| Item                 | Framework   | Usage            | Objective                       | Datatype | Syntax                               | Analogy          | Other                    |
| -------------------- | ----------- | ---------------- | ------------------------------- | -------- | ------------------------------------ | ---------------- | ------------------------ |
| `dc_deed_type`     | DC Custom   | Property records | Type of legal instrument        | Text     | `Warranty Deed`, `Deed of Trust` | Document type    | Legal classification     |
| `dc_agent_grantor` | DC Extended | Property records | Seller (Person or Organization) | Link     | `[[Person/John Doe]]`              | Seller           | Transfers ownership      |
| `dc_agent_grantee` | DC Extended | Property records | Buyer (Person or Organization)  | Link     | `[[Person/Jane Doe]]`              | Buyer            | Receives ownership       |
| `dc_date_filed`    | DC Extended | Property records | Date recorded at courthouse     | Date     | `1885-03-15`                       | Filing date      | Official record date     |
| `dc_deed_price`    | DC Custom   | Property records | Purchase price or consideration | Text     | `$400`, `Love and Affection`     | Sale price       | May be monetary or other |
| `dc_citation_vol`  | DC Custom   | Property records | Volume and page citation        | Text     | `Vol 4, Page 203`                  | Book reference   | Official record location |
| `dc_spatial_desc`  | DC Extended | Property records | Legal description of land       | Text     | `5 acres on Brushy Creek...`       | Property address | Metes and bounds         |

## Birth Certificate Properties

Properties for standard and delayed birth certificates.

| Item                 | Framework   | Usage              | Objective                                              | Datatype | Syntax                            | Analogy           | Other                                 |
| -------------------- | ----------- | ------------------ | ------------------------------------------------------ | -------- | --------------------------------- | ----------------- | ------------------------------------- |
| `dc_date_birth`    | DC Extended | Birth certificates | Date of birth                                          | Date     | `1910-05-20`                    | Birth timestamp   | Primary event date                    |
| `dc_cert_status`   | DC Custom   | Birth certificates | Standard or Delayed certificate type                   | Text     | `Standard`, `Delayed`         | Document version  | Class D = Delayed                     |
| `dc_mother_maiden` | DC Custom   | Birth certificates | Mother's maiden name (pre-marriage identity)           | Link     | `[[Person/Mary Smith]]`         | Family name       | Genealogical key                      |
| `dc_attendant`     | DC Custom   | Birth certificates | Birth attendant (midwife or doctor)                    | Text     | `Midwife [Name]`, `Dr. Smith` | Medical provider  | Delivery assistance                   |
| `dc_date_filed`    | DC Extended | Birth certificates | Date certificate was filed (crucial for delayed certs) | Date     | `1950-06-10`                    | Registration date | If born 1910 but filed 1950 = Delayed |

## Draft Record Properties

Properties for WWI and WWII draft registration cards.

| Item                     | Framework   | Usage         | Objective                                   | Datatype | Syntax                                                 | Analogy           | Other                    |
| ------------------------ | ----------- | ------------- | ------------------------------------------- | -------- | ------------------------------------------------------ | ----------------- | ------------------------ |
| `dc_draft_war`         | DC Custom   | Draft records | Which war (WWI or WWII)                     | Text     | `WWI`, `WWII`                                      | Conflict period   | Historical context       |
| `dc_identifier_serial` | DC Custom   | Draft records | Serial number (top left corner)             | Text     | `123456`                                             | ID number         | Unique identifier        |
| `dc_spatial_residence` | DC Extended | Draft records | Address at time of registration             | Link     | `[[Place/Hutto_TX]]`                                 | Home address      | Migration tracking       |
| `dc_employer`          | DC Custom   | Draft records | Employer name at registration               | Text     | `Smith Farm`                                         | Workplace         | Economic context         |
| `dc_kin_contact`       | DC Custom   | Draft records | Nearest relative (always knows address)     | Link     | `[[Person/Mother Doe]]`                              | Emergency contact | Family connection        |
| `dc_phys_desc`         | DC Custom   | Draft records | Physical description (height, build, marks) | Text     | `Tall/Slender`, `Blue eyes`, `Scar on left hand` | ID description    | Physical characteristics |

## Find a Grave Properties
Properties for Find a Grave memorial pages (digital sources).

| Item                   | Framework   | Usage        | Objective                                 | Datatype | Syntax                     | Analogy     | Other             |
| ---------------------- | ----------- | ------------ | ----------------------------------------- | -------- | -------------------------- | ----------- | ----------------- |
| `dc_fag_id`          | DC Custom   | Find a Grave | Memorial ID (unique FAG identifier)       | Number   | `12345678`               | Database ID | Primary key       |
| `dc_fag_cemetery_id` | DC Custom   | Find a Grave | Cemetery ID (FAG identifier for cemetery) | Number   | `98765`                  | Location ID | Links to cemetery |
| `dc_spatial_plot`    | DC Extended | Find a Grave | Plot location information                 | Text     | `Row 4, Grave 2`         | Address     | Burial location   |
| `dc_inscription`     | DC Custom   | Find a Grave | Transcription of headstone text           | Text     | `Gone but not forgotten` | Epitaph     | Stone text        |
| `dc_creator_user`    | DC Custom   | Find a Grave | FAG username who created memorial         | Text     | `username123`            | Author      | Memorial creator  |

## Texas Historical Commission (Atlas) Properties

Properties for THC Site Forms and Official Markers.

| Item                 | Framework | Usage     | Objective                       | Datatype | Syntax                                | Analogy        | Other                          |
| -------------------- | --------- | --------- | ------------------------------- | -------- | ------------------------------------- | -------------- | ------------------------------ |
| `dc_thc_id`        | DC Custom | THC Atlas | Unique THC Atlas number         | Number   | `12345`                             | Catalog number | Official identifier            |
| `dc_thc_status`    | DC Custom | THC Atlas | Designation status (list)       | List     | `RTHL`, `HTC`, `SAL`            | Award badges   | Multiple designations possible |
| `dc_thc_location`  | DC Custom | THC Atlas | Physical location description   | Text     | `2 miles south of Hutto on FM 1660` | Directions     | Marker location                |
| `dc_thc_narrative` | DC Custom | THC Atlas | Summary of historical narrative | Text     | `Site of original...`               | Description    | Historical context             |
| `dc_thc_sponsor`   | DC Custom | THC Atlas | Who applied for the marker      | Text     | `Hutto Historical Society`          | Applicant      | Marker sponsor                 |

##  Newspaper Clipping Properties

Properties for newspaper articles, obituaries, and clippings.

| Item                 | Framework   | Usage               | Objective                | Datatype | Syntax                                         | Analogy          | Other                  |
| -------------------- | ----------- | ------------------- | ------------------------ | -------- | ---------------------------------------------- | ---------------- | ---------------------- |
| `dc_publisher`     | DC Standard | Newspaper clippings | Newspaper name           | Text     | `The Taylor Daily Press`                     | Publication name | Source publication     |
| `dc_citation_page` | DC Custom   | Newspaper clippings | Page and column citation | Text     | `Page 4, Col 2`                              | Page reference   | Location in paper      |
| `dc_headline`      | DC Custom   | Newspaper clippings | Article headline/title   | Text     | `Local Man Dies`                             | Article title    | Headline text          |
| `dc_news_type`     | DC Custom   | Newspaper clippings | Type of article          | Text     | `Obituary`, `Social`, `Crime`, `Legal` | Article category | Content classification |

## City Directory Properties

Properties for city directory entries (pre-internet phone books).

| Item                   | Framework   | Usage            | Objective                    | Datatype | Syntax                  | Analogy          | Other                               |
| ---------------------- | ----------- | ---------------- | ---------------------------- | -------- | ----------------------- | ---------------- | ----------------------------------- |
| `dc_dir_year`        | DC Custom   | City directories | Year of directory            | Number   | `1940`                | Publication year | Directory edition                   |
| `dc_relation_spouse` | DC Extended | City directories | Spouse listed in parentheses | Link     | `[[Person/Jane Doe]]` | Family member    | Often in format: "Doe, John (Jane)" |
| `dc_dir_job`         | DC Custom   | City directories | Occupation listed            | Text     | `Farmer`              | Job title        | Employment info                     |
| `dc_dir_race`        | DC Custom   | City directories | Race code indicator          | Text     | `(c)`, `*`          | Category marker  | Denotes "Colored"                   |
| `dc_spatial_addr`    | DC Extended | City directories | Street address               | Text     | `123 Main St`         | Home address     | Residential location                |

---

## Reusable Universal Properties

These properties can be used across multiple record types, with context provided by `dc_type`.

| Item                     | Framework   | Usage            | Objective                                 | Datatype | Syntax                    | Analogy          | Other                                   |
| ------------------------ | ----------- | ---------------- | ----------------------------------------- | -------- | ------------------------- | ---------------- | --------------------------------------- |
| `dc_identifier_record` | DC Custom   | All record types | Universal record identifier               | Text     | Varies by type            | ID number        | Replaces type-specific IDs              |
| `dc_date_primary`      | DC Extended | All record types | Primary event date (context from type)    | Date     | `1880-06-01`            | Main timestamp   | Census date, death date, birth date     |
| `dc_spatial_primary`   | DC Extended | All record types | Primary location (context from type)      | Link     | `[[Place/Hutto_TX]]`    | Main location    | Death place, residence, marker location |
| `dc_agent_primary`     | DC Extended | All record types | Primary agent/actor (context from type)   | Link     | `[[Person/John Doe]]`   | Main person      | Informant, grantor, employer            |
| `dc_agent_secondary`   | DC Extended | All record types | Secondary agent/actor (context from type) | Link     | `[[Person/Jane Doe]]`   | Secondary person | Undertaker, grantee, attendant          |
| `dc_reference_code`    | DC Custom   | All record types | Citation or reference code                | Text     | `ED 5, Page 4`          | Citation         | Enum district, vol/page, page/col       |
| `dc_demographic_race`  | DC Custom   | All record types | Racial designation                        | Text     | `B`, `Colored`, `W` | Category         | Historical terminology                  |
| `dc_description_cause` | DC Custom   | All record types | Cause or condition description            | Text     | `Influenza`             | Reason           | Medical cause, condition                |
| `dc_role_primary`      | DC Custom   | All record types | Primary role or relationship              | Text     | `Head`, `Wife`        | Position         | Household role, relationship            |

## CIDOC-CRM P-Code Properties
Properties using official CIDOC-CRM property codes for historical relationships.

###### Proposed modifications
P107i_is_current
P107_has_current


| Item                                   | Framework | Usage             | Objective                            | Datatype | Syntax                        | Analogy         | Other                    |
| -------------------------------------- | --------- | ----------------- | ------------------------------------ | -------- | ----------------------------- | --------------- | ------------------------ |
| `P11_had_participant`                  | CIDOC-CRM | Events            | Who participated in the event        | Link     | `[[Person/John Doe]]`         | Guest list      | Event → Person link      |
| `P7_took_place_at`                     | CIDOC-CRM | Events            | Where the event occurred             | Link     | `[[Place/Shiloh Cemetery]]`   | Venue           | Event → Place link       |
| `P4_has_time_span`                     | CIDOC-CRM | Events            | When the event happened              | Date     | `1918-11-12`                  | Event date      | Event → Date link        |
| `P70_documents`                        | CIDOC-CRM | Evidence → Events | What event does this evidence prove  | Link     | `[[Event/Death_JohnDoe]]`     | Proof link      | Evidence → Event bridge  |
| `P89_falls_within`                     | CIDOC-CRM | Places            | Spatial hierarchy (plot in cemetery) | Link     | `[[Place/Hutto_Texas]]`       | Containment     | Place → Place hierarchy  |
| `P107_has_current_or_former_member`    | CIDOC-CRM | Groups            | Who is in the family/group           | Link     | `[[Person/John Doe]]`         | Membership      | Group → Person link      |
| `P107i_is_current_or_former_member_of` | CIDOC-CRM | Persons           | Inverse: Person is member of group   | Link     | `[[Sheet/Family_Group_Doe]]`  | Belonging       | Person → Group (inverse) |
| `P108_has_produced`                    | CIDOC-CRM | Objects           | Who made the object                  | Link     | `[[Event/Carving_Headstone]]` | Creator         | Object → Event link      |
| `P98i_was_born`                        | CIDOC-CRM | Persons           | Inverse: Person was born in event    | Link     | `[[Event/Birth_JohnDoe]]`     | Birth event     | Person → Event (inverse) |
| `P100i_died_in`                        | CIDOC-CRM | Persons           | Inverse: Person died in event        | Link     | `[[Event/Death_JohnDoe]]`     | Death event     | Person → Event (inverse) |
| `P129_is_about`                        | CIDOC-CRM | All               | What is this note about (subject)    | Link     | `[[Person/John Doe]]`         | Topic           | Subject relationship     |
| `P2_has_type`                          | CIDOC-CRM | All               | Links to SKOS type definition        | Link     | `[[EVENT_DEATH]]`             | Classification  | Type relationship        |
| `P168_place_is_defined_by`             | CIDOC-CRM | Places            | Geographic coordinates               | Text     | `30.542, -97.546`             | GPS coordinates | Lat, Long format         |

## SKOS Vocabulary Properties
Properties for SKOS concept notes that organize controlled vocabularies.

| Item               | Framework | Usage         | Objective                         | Datatype | Syntax                                          | Analogy         | Other              |
| ------------------ | --------- | ------------- | --------------------------------- | -------- | ----------------------------------------------- | --------------- | ------------------ |
| `skos_prefLabel` | SKOS      | SKOS concepts | Preferred term/label              | Text     | `Death Certificate`                           | Main name       | Official term      |
| `skos_altLabel`  | SKOS      | SKOS concepts | Alternative terms/synonyms        | List     | `["Death Record", "Certificate of Death"]`    | Also known as   | Synonyms           |
| `skos_broader`   | SKOS      | SKOS concepts | Parent category (broader term)    | Link     | `[[Vital Record]]`                            | Parent category | Upward hierarchy   |
| `skos_narrower`  | SKOS      | SKOS concepts | Child categories (narrower terms) | List     | `[[Coroner's Report]], [[Death Certificate]]` | Subcategories   | Downward hierarchy |
| `skos_related`   | SKOS      | SKOS concepts | Related concepts (associative)    | List     | `[[Burial Permit]], [[Obituary]]`             | See also        | Related terms      |
| `skos_scopeNote` | SKOS      | SKOS concepts | Definition or usage note          | Text     | `An official legal document...`               | Definition      | Explanation        |
| `skos_notation`  | SKOS      | SKOS concepts | Code or notation for concept      | Text     | `CENS_POPU_1900`                              | Code            | Type identifier    |

## Record Type Code System
Type codes used in `dc_type` property to identify record types and link to SKOS concepts.

| Item               | Framework | Usage              | Objective                         | Datatype | Syntax                 | Analogy          | Other                 |
| ------------------ | --------- | ------------------ | --------------------------------- | -------- | ---------------------- | ---------------- | --------------------- |
| `CENS_POPU_1900` | Type Code | Census records     | 1900 Population Census            | Text     | `[[CENS_POPU_1900]]` | Book edition     | Links to SKOS concept |
| `CENS_AGRI_1880` | Type Code | Census records     | 1880 Agricultural Census          | Text     | `[[CENS_AGRI_1880]]` | Schedule type    | Links to SKOS concept |
| `CENS_SLAV_1860` | Type Code | Census records     | 1860 Slave Schedule               | Text     | `[[CENS_SLAV_1860]]` | Special schedule | Links to SKOS concept |
| `DETH_TX_STD`    | Type Code | Death certificates | Texas Standard Death Certificate  | Text     | `[[DETH_TX_STD]]`    | Form version     | Links to SKOS concept |
| `DETH_TX_DEL`    | Type Code | Death certificates | Texas Delayed Death Certificate   | Text     | `[[DETH_TX_DEL]]`    | Delayed filing   | Links to SKOS concept |
| `BRTH_TX_STD`    | Type Code | Birth certificates | Texas Standard Birth Certificate  | Text     | `[[BRTH_TX_STD]]`    | Standard form    | Links to SKOS concept |
| `BRTH_TX_DEL`    | Type Code | Birth certificates | Texas Delayed Birth Certificate   | Text     | `[[BRTH_TX_DEL]]`    | Delayed filing   | Links to SKOS concept |
| `MILT_DRAFT_WW1` | Type Code | Draft records      | WWI Draft Registration Card       | Text     | `[[MILT_DRAFT_WW1]]` | War period       | Links to SKOS concept |
| `MILT_DRAFT_WW2` | Type Code | Draft records      | WWII Draft Registration Card      | Text     | `[[MILT_DRAFT_WW2]]` | War period       | Links to SKOS concept |
| `PROP_DEED_WARR` | Type Code | Property records   | Warranty Deed                     | Text     | `[[PROP_DEED_WARR]]` | Deed type        | Links to SKOS concept |
| `PROP_DEED_TRST` | Type Code | Property records   | Deed of Trust                     | Text     | `[[PROP_DEED_TRST]]` | Deed type        | Links to SKOS concept |
| `MEMO_INDIV`     | Type Code | Find a Grave       | Individual Memorial               | Text     | `[[MEMO_INDIV]]`     | Memorial type    | Links to SKOS concept |
| `NEWS_OBIT`      | Type Code | Newspaper          | Obituary article                  | Text     | `[[NEWS_OBIT]]`      | Article type     | Links to SKOS concept |
| `DIRC_1940`      | Type Code | City Directory     | 1940 City Directory               | Text     | `[[DIRC_1940]]`      | Directory year   | Links to SKOS concept |
| `SITE_ATLAS_THC` | Type Code | Site Atlas         | Texas Historical Commission Atlas | Text     | `[[SITE_ATLAS_THC]]` | Atlas type       | Links to SKOS concept |

# Process
## Prerequisites

Before creating notes with the Corpus schema:

1. **Registry Setup:** Ensure the registry system is configured (see [[32-corpus_registry.md]])
   - Counter file created at `09-Registry/09.01-Counters.md`
   - Minter script installed in Templater scripts folder
   - Templates updated to use minter function for `pid_ark` generation

## Schema Implementation Workflow (process for organization of records)
1. **Determine Record Type**
   - Identify the type of evidence document
   - Select appropriate type code (e.g., `CENS_POPU_1900`, `DETH_TX_STD`)
   - Link `dc_type` to SKOS concept note
2. **Add Global Header Properties**
   - Set `uid` (unique identifier)
   - Set `pid_ark` (permanent identifier) - **Auto-generated via registry system when using Templater templates**
   - Set `dc_type` (link to **SKOS** concept)
   - Set `dc_format` (file format)
   - Set `dc_provenance` (repository)
   - Set `dc_source_url` (record URL)
   - Set `dc_mentions` (people/entities)
3. **Add Record-Specific Properties**
   - Use properties from appropriate section (Death Cert, Census, etc.)
   - Prefer reusable properties when possible
   - Only add properties for data actually present on form
4. **Link to Events (if applicable)**
   - Add `P70_documents` property linking to Event note
   - Event note should have reciprocal `P11_had_participant`, `P7_took_place_at`, `P4_has_time_span`
5. **Validate Property Names**
   - All DC properties must have `dc_` prefix
   - All CRM properties must use official P-Codes
   - All property names use underscores, no spaces

## Data Import Methods
Data is imported into the Corpus vault through manual entry using templates. The system distinguishes between structured data (properties) and unstructured data (narrative content).

### The Golden Rule of Properties
**Do not invent data.** If the form is blank, leave the property blank or delete it. Only record data that is actually present on the source document.

### Structured Data Import (YAML Frontmatter)
Structured data goes in the YAML frontmatter at the top of the note:
- **Dates, Names, IDs, URLs:** All go in YAML properties
- **Repository Information:** Use `dc_provenance` for repository name and `dc_source_url` for the direct link
- **Best Practice for URLs:** If the URL is stable (like a Permalink), put it in `dc_source_url`. If it's a dynamic search result, try to find the "Share" or "Permanent Link" button on the repository site first
- **Links to Entities:** Use `dc_mentions` for people/entities mentioned in the record
- **Links to Events:** Use `P70_documents` to link Evidence notes to Event notes

### Unstructured Data Import (Markdown Body)
Unstructured data that **doesn't fit into properties** goes in the markdown body of the note (below the `---` YAML frontmatter):
- **Transcriptions:** Full text transcriptions of documents
- **Illegible Text:** Partial readings or uncertain interpretations
- **Margin Notes:** Handwritten annotations or administrative notes
- **Physical Descriptions:** Details about seals, stamps, paper condition
- **Observations:** Researcher notes about discrepancies or connections

### Body Template Structure for Evidence Notes

Structure the body of Evidence notes to capture unstructured details:

```markdown
---
[YAML Frontmatter]
---

# [[Title of Record]]

## 📝 Transcription
> [!quote]
> "I hereby certify that I attended the deceased from Jan 1 to Jan 14..."
> *(Paste your full transcription here)*

## 🔍 Visual Details & Notes
- **Stamps:** Stamped "VOID" in red ink on the bottom left corner.
- **Handwriting:** The cause of death is difficult to read; looks like "Pneumonia" but could be "Pleurisy".
- **Margin Notes:** Someone wrote "See file 404" in pencil in the margin.

## 🔗 Links & Analysis
- This record contradicts the date found in [[Headstone of John Doe]].
- The "Undertaker" listed here (W.H. Smith) matches the one in the [[1920 City Directory]].
```

### Import Workflow

1. **Create Note from Template**
   - Use appropriate template from `03-Templates` folder
   - Select template matching record type (Evidence, Event, Person, Place)
2. **Fill Structured Data**
   - Add all applicable properties from schema tables
   - Only include properties for data actually present on source
   - Use ISO 8601 date format (YYYY-MM-DD)
   - Link to SKOS concepts using `[[Wikilinks]]`
3. **Add Repository Information**
   - Set `dc_provenance` to repository name (e.g., "Ancestry.com")
   - Set `dc_source_url` to permanent/permalink URL when available
   - Use stable URLs rather than dynamic search results
4. **Add Unstructured Data**
   - Add transcription in body if needed
   - Document visual details and observations
   - Note discrepancies or connections to other records
5. **Link to Related Notes**
   - Link to Entity notes (People, Places) using `dc_mentions`
   - Link to Event notes using `P70_documents` (Evidence → Event)
   - Create reciprocal links in Event notes

### Import Best Practices
- **Start with Templates:** Always use templates to ensure proper structure
- **Follow Golden Rule:** Never invent data - leave blank if not present
- **Use Permanent URLs:** Prefer permalinks over dynamic search URLs
- **Document Everything:** Put transcriptions and observations in body, not properties
- **Link Consistently:** Use `[[Wikilinks]]` format for all internal links
- **Validate Properties:** Ensure all properties use correct prefixes (`dc_`, `P[#]_`, `skos_`)

## Templates
Ready-to-use YAML templates for creating Evidence, Entity, and Relation notes are available in [[32-corpus_templates.md]]. These templates implement the complete schema architecture and ensure consistent property usage across all notes.

# Reference

## Input
Typical starting point:
- Scanned document or digital record
- Record type identification
- Basic information from document (names, dates, places)
- Repository source and URL

## Output
Expected result:
- Complete Evidence note with all applicable properties
- Properly linked to Entity notes (People, Places)
- Connected to Event notes via `P70_documents`
- `dc_type` linked to appropriate SKOS concept
- All properties using correct prefixes and naming conventions

## Property Prefix Summary

| Prefix    | Framework   | Purpose                  | Example                                       |
| --------- | ----------- | ------------------------ | --------------------------------------------- |
| `dc_`   | Dublin Core | Document metadata        | `dc_title`, `dc_date_primary`             |
| `P[#]_` | CIDOC-CRM   | Historical relationships | `P11_had_participant`, `P7_took_place_at` |
| `skos_` | SKOS        | Controlled vocabulary    | `skos_prefLabel`, `skos_broader`          |
| (none)    | System      | Core identifiers         | `uid`, `pid_ark`                          |

# # File Tree

```markdown
00-09-System
 ├── 00-Start_Here            # Vault Guide & "Thesaurus" Root
 ├── 01-Dashboards            # Global Analytics (e.g., "All Missing Dates")
 ├── 02-Inbox                 # Raw Web Clips & Scripts land here
 ├── 03-Templates             # Your DC & CRM YAML Templates
 ├── 04-Vocabularies (SKOS)   # [NEW] The Controlled Vocabulary Definitions
 │   ├── 04.01-Record_Types   # Notes defining "Death Certificate", "Deed"
 │   ├── 04.02-Place_Types    # Notes defining "Cemetery", "Freedom Colony"
 │   └── 04.03-Event_Types    # Notes defining "Burial", "Excavation"
 └── 09-Registry              # [NEW] PID/ARK Tracking & Counters

10-19-Projects
 ├── 11-Shiloh_Cemetery       # Project management notes (Tasks, Goals)
 └── 12-Bioarch_Field_School  # Not the data, just the project admin

20-29-Areas (The Views)
 ├── 21-People           # Dataview tables viewing "32-Entities/People"
 ├── 22-Places            # Map views of "32-Entities/Places"
 ├── 23-Sources           # Tables viewing "31-Evidence"
 └── 24-Datalog          # data changelog, for major changes only

30-39-Resources (The Database)
 ├── 31-Evidence (The Archive - the raw data / DC)
 │   ├── 31.01-Documents      # The "Container" notes (PDFs, Transcripts)
 │   ├── 31.02-Images         # Photos of Headstones
 │   └── 31.03-Datasets       # CSVs, Spreadsheets
 ├── 32-Entities (The Reality - the anchors objects / CRM)
 │   ├── 32.01-People         # Reconstructed Person Notes
 │   ├── 32.02-Places         # Physical Locations (Cemeteries, Plots)
 │   └── 32.03-Objects        # Physical Artifacts
 ├── 33-Relations (The Glue - collations of data / CRM)
 │   ├── 33.01-Events         # "Death of X", "Burial of Y"
 │   └── 33.02-Sheets         # Family Groups, Research Logs
 └── 35-Attachments           # The actual .pdf and .jpg files (hidden)
```

# Resources
- [[Index/40-49-Archives/Corpus, DC, and SKOS Blueprint]] - Original blueprint document
- [[32-corpus_templates.md]] - Ready-to-use templates for Corpus vault notes
- [[32-corpus_registry.md]] - Registry system for ARK generation and PID tracking
- [[32-properties.md]] - General property management guide
- [[06-note_creation_and_updating]] - Note creation workflow
- [[06-template_selection]] - Template selection and usage
- [Dublin Core Metadata Initiative](https://www.dublincore.org/) - Official DC documentation
- [CIDOC-CRM](https://www.cidoc-crm.org/) - Official CRM documentation
- [SKOS Simple Knowledge Organization System](https://www.w3.org/2004/02/skos/) - W3C SKOS specification

# Changelog
- 2025-01-27 - Version 1.0.0 - Initial schema documentation guide created from blueprint
- 2025-01-27 - Version 1.1.0 - Added data import methods section covering structured/unstructured data, Golden Rule, repository URLs, body template structure, and import workflow
- 2025-01-27 - Version 1.2.0 - Moved templates section to separate guide ([[32-corpus_templates.md]]) and added link reference
- 2025-01-27 - Version 1.3.0 - Added registry system references to `pid_ark` documentation, prerequisites section mentioning registry setup, and link to [[32-corpus_registry.md]]
