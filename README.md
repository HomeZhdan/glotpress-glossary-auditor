# GlotPress Glossary Auditor & Editor

A standalone, 100% offline HTML tool for WordPress Polyglots teams (GTEs and Locale Managers) to audit, clean, and edit GlotPress glossary CSV files (`en,<locale>,pos,description`) directly in the browser — no setup or installation required.

## How to Use

* **Online (no download required):** [Open GlotPress Glossary Auditor](https://homezhdan.github.io/glotpress-glossary-auditor/glotpress-glossary-editor.html) directly in your browser. All processing happens locally — your CSV files are never uploaded to any server.
* **Offline:** Download `glotpress-glossary-editor.html` from this repository and open it in any modern web browser.

Then drag & drop your GlotPress glossary CSV file onto the page (or click **Import CSV**), review detected issues, apply bulk or inline fixes, and export the cleaned CSV.

All changes are automatically backed up in your browser's `localStorage` until you clear the session.

## Validation Checks

Rules are grouped by severity and can be toggled individually via the **Rules** button:

* **Errors:** Empty original or translation, exact duplicates (`en + POS + translation`), invalid/empty POS, invisible/control characters (preserves ZWNJ/ZWJ/LRM/RLM), embedded line breaks (in `en`, translation, or POS), CSV column count mismatch.
* **Warnings:** Non-breaking spaces (NBSP; allowed in French and typographic contexts such as digit groups, units, dashes, and single-letter words in translations/descriptions), multi-term originals or translations (`, ; / | ، 、`), leading/trailing spaces and consecutive spaces or tabs (in `en`, translation, or POS), trailing punctuation mismatches (script-aware), unmatched brackets/quotes, mixed scripts within a word (32 Unicode scripts, e.g. Latin+Cyrillic, Devanagari+Gujarati; ignores CJK/Hangul/Thai combinations including attached Latin), unexpected scripts for the current locale (allows Latin for brand/API names), HTML/Markdown formatting.
* **Info:** Untranslated terms (ignores all-caps acronyms and abbreviations), parenthetical notes in translations, long entries (>60 chars), missing descriptions for duplicates/multi-term entries, plus optional checks for duplicate `en`, duplicate translations, and case mismatches.

## Features

* **Visual Anomaly Highlighting:** Highlights edge spaces, double spaces, tabs, NBSP, invisible characters, line breaks, and multi-term separators directly in the table.
* **Auto-Fix & Quick Actions:** Bulk cleanup for whitespace, invisible characters, NBSP, line breaks, POS casing, and exact duplicates. One-click splitting of multi-term translations into separate rows.
* **Inline Editing:** Edit cells directly with `Tab`/`Enter` navigation, undo/redo (`Ctrl+Z` / `Ctrl+Y`), and per-row revert to original values.
* **Search, Filter & Replace:** Filter by severity, specific issue, POS, or description. Supports case-sensitive, RegEx, exact, and inverted search, plus Find & Replace (`Ctrl+H`) with live preview.
* **Export Options:** Download all rows (UTF-8), filtered rows only, UTF-8 with BOM (for Excel), copy CSV to clipboard, or export a plain-text Audit Report (`.txt`).

## Feedback

Found a bug or want to suggest a new validation check for your locale? Please reach out in the `#polyglots` channel on Make WordPress Slack or send a direct message (DM) to `@zhdan`.
