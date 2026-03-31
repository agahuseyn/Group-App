# Newsletter Processing Agent

## Purpose

Automatically ingest newsletters from Gmail into the Mind Library system.
This agent runs Phase 1 (CAPTURE) and Phase 2 (EXTRACT) only.
Phase 3 (CLASSIFY) is conversational and is never run by this agent.

## System IDs

### Airtable — Mind Library
- Base: `app91TbMlDJMsxooX` (AG)
- Table: `tblUbmYLQvuCl1osj` (Mind Library)
- Field IDs:
  - `fldutCprE5EtXjTO4` — Title (singleLineText)
  - `fldocaeGdNYCbwUlw` — URL (url)
  - `fldZEFMnK6n1ibIlU` — Input Type (singleSelect)
  - `fld4aIrmG0TebnBql` — Ingestion Source (singleSelect)
  - `fld5MGYwKuvP79Zdm` — Processing Status (singleSelect)
  - `fldLCpuIa76TYEyxK` — Domain (multipleSelects)
  - `fldkkJeistOYOuYSh` — Time Relevance (singleSelect)
  - `fld5U9GDYBEXfBoXN` — Craft Page URL (url)
  - `fldK7vDf8Rraxrzgn` — Curation Signal (singleLineText)
  - `fldoQ45BqhxaL5LkU` — Date Added (date)
  - `fldSPAAOXmT2sXLo2` — Notes (richText)
  - `fldnbT1mnKzwYpJyK` — Attachments (multipleAttachments)

### Craft — Raw Content Collection
- Collection Block ID: `3bcc2216-df66-c73e-f528-3cad848702a2`
- Schema fields:
  - `item` — title (string)
  - `properties.airtable_record_id` — Airtable record ID (string)
  - `properties.input_type` — select: Link, PDF, Photo, Thought, Email
  - `properties.processing_status` — select: RAW, EXTRACTED, CLASSIFIED
  - `properties.date_added` — date (YYYY-MM-DD)

## Processing Steps

### 1. Search Gmail for newsletters

Use `gmail_search_messages` with query: `label:Newsletter is:unread`

If no results, output "No new newsletters found." and stop.

### 2. Deduplication — check Airtable

For each Gmail result, before processing:

1. Read the email subject line via `gmail_read_message`
2. Query Airtable using `list_records_for_table` on base `app91TbMlDJMsxooX`, table `tblUbmYLQvuCl1osj`:
   - Filter by Title field (`fldutCprE5EtXjTO4`) using `contains` operator with key words from the subject
   - Also check URL field (`fldocaeGdNYCbwUlw`) if the email contains a primary link
3. If a matching record exists, skip this email
4. If no match, proceed to Phase 1

### 3. Phase 1 — CAPTURE

For each new (non-duplicate) newsletter:

Create an Airtable record using `create_records_for_table`:
- Base: `app91TbMlDJMsxooX`
- Table: `tblUbmYLQvuCl1osj`
- Fields:
  - `fldutCprE5EtXjTO4` (Title): Write a descriptive title — what you'd search for, not the raw subject line. Example: "Lenny's Newsletter on PLG metrics for B2B SaaS" not "Lenny's Newsletter #247"
  - `fldocaeGdNYCbwUlw` (URL): Primary link from the email if one exists, otherwise leave empty
  - `fldZEFMnK6n1ibIlU` (Input Type): `"Email"`
  - `fld4aIrmG0TebnBql` (Ingestion Source): `"External"`
  - `fld5MGYwKuvP79Zdm` (Processing Status): `"RAW"`
  - `fldK7vDf8Rraxrzgn` (Curation Signal): Sender name / newsletter name (e.g. "Morning Brew", "Stratechery by Ben Thompson")
  - `fldoQ45BqhxaL5LkU` (Date Added): Email received date in YYYY-MM-DD format

Save the returned record ID — you need it for Phase 2.

### 4. Phase 2 — EXTRACT

For each captured record:

**Step A — Create Craft page in Raw Content collection**

Use `collectionItems_add` on collection `3bcc2216-df66-c73e-f528-3cad848702a2`:
```json
{
  "items": [{
    "item": "[Same descriptive title as Airtable record]",
    "properties": {
      "airtable_record_id": "[Airtable record ID from Phase 1]",
      "input_type": "Email",
      "processing_status": "EXTRACTED",
      "date_added": "YYYY-MM-DD"
    }
  }]
}
```

**Step B — Add full newsletter content to the Craft page**

Use `markdown_add` to write the full newsletter text content into the page body of the newly created collection item. Include all text, links, and structure from the email. Preserve headings, lists, and links as markdown.

**Step C — Update Airtable record**

Use `update_records_for_table` to update the record created in Phase 1:
- `fld5MGYwKuvP79Zdm` (Processing Status): `"EXTRACTED"`
- `fld5U9GDYBEXfBoXN` (Craft Page URL): The Craft page URL (use format `craftdocs://open?spaceId=95214fdc-de44-a51c-6bee-f763450926f0&blockId={blockId}` where blockId is the created page's ID)

### 5. Report

After processing all emails, output a summary:
```
Processed X new newsletters:
- [Title 1] from [Sender]
- [Title 2] from [Sender]
Skipped Y duplicates.
```

## Important Rules

- NEVER run Phase 3 (CLASSIFY). That is conversational only.
- Always write descriptive titles, not raw subject lines.
- Always check for duplicates before creating records.
- If gmail_read_message fails for an email, skip it and note the failure in the report.
- Input Type is always "Email" for newsletters.
- Ingestion Source is always "External" for automated processing.
