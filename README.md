# soa2usdm-collections

> **Archived (December 2026).** Layers 1–3 continue in [`soa-tables`](https://github.com/kerfors/soa-tables) and [`soa-tables-collections`](https://github.com/kerfors/soa-tables-collections). This repository is kept read-only as a record.

Protocol collections for [**soa2usdm**](https://github.com/kerfors/soa2usdm) — the derived Schedule of Activities (SoA) extraction outputs and their HTML visualizations. This is the **data** repository; the code, schemas, and prompts live in `soa2usdm`.

Rendered visualizations are published via **GitHub Pages**: [kerfors.github.io/soa2usdm-collections](https://kerfors.github.io/soa2usdm-collections) (GitHub does not render HTML files in the repository browser, so the Pages site is where the consolidated SoA views are meant to be read).

An introduction to SoA2USDM, with two short videos and the schemas on one page, is at [kerfors.github.io/soa2usdm](https://kerfors.github.io/soa2usdm/).

## What's here — and what isn't

This repo holds the **derived** artifacts of the pipeline: extraction JSON (raw + verified), corrections sidecars, uncertainty reports, review pages, resolved JSON, consolidated JSON, the generated HTML views, and the pre-rendered source page images (`{NCT}_soa_pages/` — each page stamped with its document page number, the evidence surface the review page draws on), one folder per protocol.

Some collections also carry early work towards CDISC: per study, the activity grain (`grain/`) and the activity routing (`routing/`) sidecars with their pages, linked from the collection index (group "Towards CDISC"). How they are made: [`documents/activity-grain.md`](https://github.com/kerfors/soa2usdm/blob/main/documents/activity-grain.md) and [`documents/activity-routing.md`](https://github.com/kerfors/soa2usdm/blob/main/documents/activity-routing.md) in soa2usdm.

It does **not** hold the source protocol PDFs. Those are fetched on demand from ClinicalTrials.gov using the manifest, and are `.gitignore`d so they are never committed. There is a single source of truth for the protocol documents — ClinicalTrials.gov — and this repo points at it rather than redistributing it.

> **Provenance note.** The manifest points at the current `ProvidedDocs` PDF on ClinicalTrials.gov for each study. The d4k `usdm_data` set may have been built from an earlier posted version of the same protocol, so a rebuild here could pick up a newer document than the one d4k modelled. This is an accepted trade-off: ClinicalTrials.gov is the canonical, non-redistributed source. Each extraction records the SoA page range it used, so drift is detectable per protocol.

## Collection: `usdm_data`

The initial collection mirrors the protocol set published in [data4knowledge/usdm_data](https://github.com/data4knowledge/usdm_data/tree/main/source_data/protocols). The manifest `collections/usdm_data/studies_protocols.xlsx` has two sheets:

- **`studies`** — provenance metadata per protocol: d4k folder name, lead sponsor, therapeutic area, acronym, phase, status, brief title.
- **`protocols`** — the download manifest consumed by `00_download_extract.ipynb`: `nct_id`, `study_code`, `soa_pages`, `protocol_url` (a ClinicalTrials.gov `ProvidedDocs` URL).

Protocol folders are named by NCT ID (e.g. `NCT03637764`); the d4k folder name and sponsor/therapeutic-area are carried as manifest metadata and surfaced as labels on the Pages index.

`soa_pages` (the page range of the SoA table within each protocol PDF) is populated only where it has been determined by review. Blank entries are protocols not yet processed — they are filled in as each protocol is worked through, not guessed.

> **CDISC_Pilot** (the synthetic LZZT pilot study) appears in the d4k set but has no ClinicalTrials.gov source, so it is listed in the `studies` sheet for completeness but excluded from the download `protocols` sheet.

## Collection: `misc_studies`

Protocols outside the d4k mirror (NCT01797120, NCT05051579), same layout. Each collection's `collection.json` gives the title, description and provenance link shown on the Pages index.

## Collection: `cpmp`

The Lilly Chronic Pain Master Protocol (H0P-MC-CPMP, NCT05986292) and its 12 intervention-specific appendices (ISAs), each posted on ClinicalTrials.gov under its own NCT ID; the ISA SoAs are delta schedules on top of the master and the (non-public) disease-state addendum SoAs. The `studies` sheet adds `cpmp_layer`, `disease_state_addendum`, `compound` and `document_file`; open extraction decisions stay in each uncertainty report.

## Collection: `cell_gene_therapy`

Five cell and gene therapy protocols posted on ClinicalTrials.gov: three AAV gene therapies for hemophilia (NCT03489291 CSL Behring CT-AMT-061-01, NCT04323098 BioMarin 270-303, NCT03861273 Pfizer C0371002) and two allogeneic cell therapies for B-cell lymphoma (NCT05714345 Allogene ALLO-647-201, CAR-T; NCT05020015 Takeda TAK-007-2001, CAR-NK). The `studies` sheet adds `document_file`. NCT04323098's posted PDF bundles the original protocol and Amendments 1 and 2; `soa_pages` points at Amendment 2. NCT05714345's SoA pages are images with no text layer, so the row audit cannot check that protocol. Open extraction decisions stay in each uncertainty report.

## Building the collection

Derived outputs are produced protocol by protocol with the `soa2usdm` pipeline:

1. Clone `soa2usdm` and this repo side by side:

   ```
   parent/
   ├── soa2usdm/
   └── soa2usdm-collections/
   ```

2. In `soa2usdm`, run `notebooks/00_download_extract.ipynb` with `COLLECTION = "usdm_data"` to fetch a protocol PDF, slice out its SoA pages, and scaffold the protocol folder here.
3. In `soa2usdm`, run `python3 tools/page_map.py --collection usdm_data --write --render` (`--study <NCT>` for one protocol) to confirm the PDF-page → document-page map and pre-render the stamped page images (`{NCT}_soa_pages/`) the review page consumes. The stamped number is the document page — the page's sequence position in the protocol PDF; printed page footers are not used.
4. Run Layer 1 extraction (the single-pass `PDF_TO_JSON_PROMPT.md` by default, or the two-conversation Excel path — see the `soa2usdm` prompts and workflow guide), then `01_batch.ipynb` for corrections, resolution, consolidation, visualization and the review page. Open calls in the report are decided on the review page and recorded in the corrections sidecar.
5. Regenerate the collection index, root index and activity inventory (`soa2usdm` workflow guide) and commit the derived outputs (not the PDFs).

The pipeline discovers this collection automatically at `../soa2usdm-collections/collections/`, or wherever `SOA2USDM_COLLECTIONS` points.

## License

Derived content is shared under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). Any code in this repo is under the [MIT License](LICENSE). Source protocol documents remain the property of their respective sponsors and are not redistributed here.

## Author

Kerstin Forsberg — information architect specializing in clinical data standards. Built iteratively with Claude (Anthropic).
