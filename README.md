# GHL CSV Cleaner

**👉 Use it now (free, no sign-up): https://ttymode.github.io/ghl-csv-cleaner/**

A free CSV cleaner built for GoHighLevel imports. Drop in a messy contact export and
get back a clean, import-ready file — deduped, normalised, and mapped to GoHighLevel
headers.

**Your data never leaves your browser.** The cleaning engine is WebAssembly (built
with the Blood language) running entirely on your machine.
There is no server, no upload, and no account.

## What it does

- **Dedupe** — removes duplicate contacts, matching across email *and* phone, so the
  same person listed twice with different details still collapses to one row.
- **Opt-out safety** — if any duplicate row says opted out, the merged row keeps the
  opt-out. Cleaning a list should never resurrect someone who unsubscribed.
- **Normalise** — tidies email addresses and phone numbers into a consistent format.
- **GoHighLevel header preset** — maps common export headers (including
  `contact_first_name` / `contact_last_name` style columns) to the field names
  GoHighLevel expects on import.
- **PII scrub** — strip personally identifiable columns before sharing a file.
- **Preview & stats** — see row counts, duplicates removed, and a preview before you
  download the cleaned CSV.

Handles quoted fields and auto-detects the delimiter. In testing, 50,000 rows
cleaned in about 230 ms, and on a published 156-row fictional leads file it produced
exactly the expected 148 rows out / 8 duplicates removed, opt-out preserved.

## Good to know

- First row must be column headers; UTF-8 files only.
- Phone numbers are normalised as written — no country-code guessing, so include
  country codes in your export if you need them.
- Shared or role phone numbers (e.g. one office line for many contacts) can
  over-merge during dedupe. Check the preview stats before importing.

## How it works

`index.html` is the interface; `tool.wasm` is the cleaning engine, compiled from
Blood to WebAssembly. Everything runs client-side, which is why the tool is free to
use and your contact lists stay private.

Write-up: [I built a free CSV cleaner for GoHighLevel imports — it runs entirely in
your browser](https://dev.to/ttymode/i-built-a-free-csv-cleaner-for-gohighlevel-imports-it-runs-entirely-in-your-browser-2699)
