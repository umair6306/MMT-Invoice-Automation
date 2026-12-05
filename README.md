# MMT-Invoice-Automation
Google Apps Script pipeline that turns MakeMyTrip (MMT) flight-invoice PDFs sitting in a Google Drive folder into GST-ready rows in a Google Sheet — one parser per airline,
with duplicate-safe processing, retries and automatic resumption.


# Problem Statement

Every quarter MMT sends 4,500+ invoice PDFs across five airlines, each with a different layout. Before this project, 5–6 agents opened every PDF and copy-pasted the GST fields
into a tracker — 19 columns per row, 70–90 hours of work per quarter.

1. Copy-paste errors were inevitable — ~85,500 hand-typed values a quarter. A wrong GSTIN or amount silently breaks input-tax-credit reconciliation and only shows up months later in GSTR.
2. No traceability — nothing linked a sheet row back to the PDF it came from.
3. It didn't scale — more volume simply meant more agents and more days.


# Solution

One Apps Script pipeline. Drop the quarter's PDFs in a Drive folder, click 📂 MMT → 🚀 <Airline>, and the tracker tab fills itself.

1. Each value is read once, from the document text, by that airline's own regex — so the same rule
2. applies to invoice 1 and invoice 4,000. Amounts are normalised before writing, GSTINs are only
3. accepted at 15 characters, duplicates are skipped on re-run (by file ID and name), failures retry
4. with backoff, and a self-rescheduling trigger carries on past Apps Script's 6-minute limit until the
5. folder is empty. Every row carries a =HYPERLINK(...) back to its source PDF.


# Outcome
                                 Before                                  After

Effort per quarter	          70–90 hours	                              5–6 hours
People needed	                5–6 agents	                              1 person
Values typed by hand	         ~85,500	                                  0
Errors	                 silent, found months later in GSTR	            parsed consistently, every row traceable to its PDF

≈ 93% reduction in effort, and one person now runs all five airlines from the same menu instead of a team clearing them airline by airline.


# What it does

Drive folder (PDFs)
        │
        ├─ 1. Skip files already in the ProcessedLog  (by file ID *and* file name)
        ├─ 2. Convert PDF → temporary Google Doc  (Drive/Docs API, retry + backoff)
        ├─ 3. Extract text, then per-airline regex/extraction:
        │        vendor + customer GSTIN, bill no./date, booking ID, invoice type,
        │        place of supply, GST rate, HSN/SAC
        ├─ 4. Split service line items (fare, airport charges, misc, meal, seat, …)
        ├─ 5. Append one row per service line, with a HYPERLINK() back to the PDF
        ├─ 6. Log the file ID + status, delete the temp Doc
        └─ 7. If work remains (timeout or failures) → schedule the next run


# Reliability design

            Concern	                                                              Handling
Duplicate rows on re-run	                    ProcessedLog sheet stores file ID + file name; a re-run skips both. Name-based skipping also catches re-uploaded copies.

Bad PDFs	                                    Each failure is logged as ERROR: <message>; non-invoice PDFs as NO_DATA:; repeats as DUPLICATE:; files that keep failing become
                                              SKIPPED_PERMANENT after MAX_ATTEMPTS (4). Error rows are excluded from the "already processed" sets, so a fixed file is retried.

Apps Script 6-minute limit	                  MAX_RUNTIME_MS guard stops cleanly, then scheduleNextRun() installs a one-off trigger; when nothing is left, deleteAllTriggers() removes it.

Drive/PDF conversion throttling	              Retry with exponential backoff on conversion, and a configurable FILE_SLEEP_MS between files.

Temp file litter	                            The converted Google Doc is deleted in a finally block.

Debugging	                                    debugInvoiceByName(), debugSingleInvoice(), per-airline *_DEBUG_DUMP and clearProcessedLog() / clearDataSheet() helpers.


# Tech

Google Apps Script (V8) · DriveApp / DocumentApp / Advanced Drive API · SpreadsheetApp ·
time-driven triggers · regex-based document parsing · no external services, no API keys.
