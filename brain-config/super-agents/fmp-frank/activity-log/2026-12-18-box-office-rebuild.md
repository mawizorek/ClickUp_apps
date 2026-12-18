# 2026-12-18 · Box office rebuild, Production MAWnster

Session task: ClickUp "HANDOFF · FMP Fiona · Box office layouts" on the Agent Activity Board (warm-start block in its description). Michael continues on that same task in a fresh session.

## What happened

Started from 12-17 SQL totals on a typed-label item catalog. Michael pushed the design to a rebuild after asking for no blanks-by-design and no organizing by typed labels. Audit Anna ran two passes on the end goal. Industry check against Tessitura, Spektrix, Eventbrite shaped it: channel on the sale, comps as a price class, tender off the ticket.

Final shape: Sale (count, price snapshot, pickup; channel derived from pickup), SaleItem (per-production price list: class + price, name derived), PriceClass (Name, Kind, SortOrder), Receipt (tender + amount; cash = drawer count incl. float). 44 unstored report fields named calc_Section_Cell, 11 summary run totals, custom functions sql.Name / BO.Class / BO.Sum / BO.Receipt. Big Love price list seeded by script.

## Tools

maw-prose tools/fmp: fmp-fields.py and fmp-functions.py written from real clipboard captures and proven on first paste (unstored calcs, auto-enter calc, summaries bound by name, custom functions). fmp-tables.py and fmp-script.py ran live on this app for the first time. Missing: XML2 for layouts (coming from the Object Library v2 session).

## Lessons

- Read every screenshot closely: it caught a stored ExecuteSQL calc (frozen value), an auto-enter constant typed with quote marks, and an unstored calc that can't feed a value list.
- I claimed MAWnster auto-seeds default sale lines without checking; Anna refuted it from the DDR. Verify before stating file behavior.
- Michael's rules carried forward: blank = not entered yet; display names derive from fields; no middle-dot delimiter in his files; script anything a click-path can get wrong; import steps ship with a copy-to-Downloads command.

## Next

Layout specs (entry, Nigel's form, producer list) as object maps, then fmp-layout.py from the XML2 capture, then Perf 1 entry from paper.
