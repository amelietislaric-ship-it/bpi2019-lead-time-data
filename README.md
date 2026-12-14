# bpi2019-lead-time-data

Prepared data table for a Data Science course project (DHBW Stuttgart): forecasting the actual supplier lead time of purchase order lines.

## Files

- `po_items.csv.gz` – one row per purchase order line (251,734 rows, 27 columns), gzip-compressed CSV.

## Source and licence

The table is derived from the public event log **BPI Challenge 2019**:

- Boudewijn van Dongen (2019): *BPI Challenge 2019*. 4TU.ResearchData. https://doi.org/10.4121/uuid:d06aff4b-79f0-45e6-8ec8-e19730c248f1
- Licence of the original data: **CC BY 4.0** (https://creativecommons.org/licenses/by/4.0/)

## What was changed

The original file (XES event log, about 700 MB) has one block of events per order line. For this table, the case attributes of each line were copied, and a few values were taken from its events: the time stamp and the net worth of the first "Create Purchase Order Item" event, the time stamps of the first and last "Record Goods Receipt" event, the number of goods receipts and events, the time stamps of the first and last event, the name of the first event, and a few flags (item deleted, goods receipt cancelled, created by a batch user). Time stamps are cut to whole seconds. Nothing else was changed, and no rows were removed. The code that builds the table (`parse_xes_to_items`) is part of the course notebook.

This table is an adapted version of the original data and is shared under the same licence (CC BY 4.0) with the attribution above.
