# AIAG-VDA DFMEA Excel Template (1st Edition) — With Live AP & RPN Formulas

Free, ready-to-use **AIAG & VDA FMEA Handbook (1st Edition)** Design FMEA Excel template (`.xlsx`) with **live Excel formulas for Action Priority (`AP`: H / M / L) and `RPN`**, pre-populated with a complete sample (**Bicycle Brake System DFMEA**).

> **Download the Template:**  
> Open [`AIAG-VDA-DFMEA-Excel-Template-with-AP-Formulas.xlsx`](./AIAG-VDA-DFMEA-Excel-Template-with-AP-Formulas.xlsx) and click **Download raw file** (or the download icon in the top-right corner).

---

## What Is Included in This `.xlsx` Workbook

- **Sheet 1 — Step 1: Planning & Preparation Summary**
  - Document number, revision, company/customer fields, product/part number, design lead, CFT members, confidentiality level, and scope.
- **Sheet 2 — Steps 2–7: AIAG-VDA DFMEA Worksheet**
  - **Step 2 (Structure Analysis):** Higher-Level System, Focus Element, Lower-Level Element
  - **Step 3 (Function Analysis):** Linked Higher, Focus, and Lower Functions
  - **Step 4 (Failure Analysis):** Failure Effects (`FE`) with Severity (`S`), Failure Modes (`FM`), Failure Causes (`FC`)
  - **Step 5 (Risk Analysis):** Prevention Control (`PC`), Occurrence (`O`), Detection Control (`DC`), Detection (`D`), **live Excel formula for Action Priority (`AP`: H / M / L)**, and **live `RPN` formula (`S × O × D`)**
  - **Step 6 (Optimization):** Prevention/Detection Actions, Responsible Person, Target Date, Status, Post-Action `S/O/D`, and **live post-action `AP` & `RPN` formulas**

You can freely use, modify, and share this `.xlsx` template for internal engineering reviews, IATF 16949 audits, or customer submissions.

---

## Tired of Maintaining FMEA Structure Trees & Merged Cells Manually in Excel?

Excel works well for sharing finished reports, but authoring and maintaining an AIAG-VDA FMEA directly in spreadsheets quickly breaks down:
- Updating a Higher-Level Function or Failure Effect means manually fixing dozens of merged rows.
- Sharing one Failure Cause (`FC`) across multiple Failure Modes creates duplicate rows and out-of-sync edits.
- Maintaining nested `AP` table formulas across hundreds of rows is fragile.

This template was generated in one click using **[Simple DFMEA](https://simple-dfmea.pages.dev/?lang=en)** — a lightweight, **100% browser-local AIAG-VDA FMEA workbench**:

![Simple DFMEA Workbench Preview](./preview.png)

### Key Benefits of Simple DFMEA
- **100% Local-First (Zero Cloud Upload):** All engineering structures, failure nets, and ratings stay strictly inside your browser (`localStorage` + portable `.json` backups). Confidential NDA design data never leaves your computer.
- **Visual Structure Tree & Failure Net (`FE–FM–FC`):** Edit `Higher > Focus > Lower` elements on the left and watch the AIAG-VDA worksheet sync live on the right.
- **Smart FC Aggregation & Sync:** One Failure Cause linked to multiple Failure Modes stays on one clean row with auto-computed max Severity (`S`).
- **1-Click Formula-Ready Excel (`.xlsx`) Export:** Generates the exact workbook format included in this repository.
- **Instant EN / JA Bilingual UI:** Switch interface, S/O/D rating guides, and Excel headers between English and Japanese in one click.
- **Zero Install / No Sign-Up Required:** Runs in Chrome or Edge without admin rights.

### Try It Free in Your Browser
- **Product Overview & 30s Demo Video:** https://simple-dfmea.pages.dev/?lang=en
- **Launch Free Workbench (No Sign-Up, up to 5 FMEA rows + full Excel export):** https://simple-dfmea.pages.dev/app?lang=en
- **Pro License:** **$29 one-time** (no subscription, unlimited rows, JSON import, **2 devices included**, 14-day offline use)

---

## Keywords
`AIAG-VDA FMEA`, `DFMEA Excel Template`, `Design FMEA`, `Action Priority Formula Excel`, `AIAG-VDA 1st Edition`, `IATF 16949`, `Failure Net`, `Quality Engineering`, `Reliability Engineering`
