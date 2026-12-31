# Zenodo Deposit Records — Batch 1

Copy-paste source for the five deposit forms. Create each as a draft, **reserve the DOI**, then paste
the reserved DOI into the table at the bottom and send it to me. The cover/citation edits happen after
that, so each document is exported exactly once.

> **Reconciliation update (August 2026).** The FD-BL corpus reconciliation conformed the corpus to the
> governing stack — **FD-BL** (definition), **FD-LD**, and the determinations **FD-BL-D1** (mode of
> discharge), **FD-BL-D2** (indication integrity), and **FD-EV** (envelope). Of the five records below,
> only **#1 Tiered Assessment Framework** changed as a result (an FD-BL by-reference conformance);
> **#2–#5 are unchanged** by the reconciliation. One deposit **outside this batch — the SMR Facility-Class
> Design Basis (DBA-MA-SMR-FC1)** — also changed and needs a new version; it is recorded in
> *Reconciliation re-versions* below. The published PDFs for the changed documents have been
> regenerated from the conformed sources.

**Applies to all five records:**

- **Creator:** Roxey, Timothy E. — ORCID `0009-0002-9482-8679`
- **Affiliation:** Eclectic Technologies *(free text)*
- **Publisher:** Eclectic Technologies
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Language:** English
- **Visibility:** Public

---

## 1. Tiered Assessment Framework

- **Title:** Tiered Assessment Framework for Cognitive Errors in Generative AI Systems: A Quality Assurance Methodology for Industrial Control Systems
- **Resource type:** Publication → Report
- **Version:** v2.10
- **Publication date:** 2026-10
- **Reconciliation status:** **Done** — conformed to FD-BL by reference; re-versioned and published as v2.6 (version DOI `10.5281/zenodo.21813691`, 5 Aug 2026), superseding v2.5 (`10.5281/zenodo.21363866`).
- **v2.7**, version DOI `10.5281/zenodo.22726006`, published 12 September 2026, superseding v2.6. It repairs the determinism/placement fusion at §2.4, qualifies the Mid band at six sites, reconciles the band definitions on the maloperation and loss-of-service entry routes, and carries an erratum notice naming both DOI-bearing predecessors. Its own revision history is defective: it holds no entry for v2.6 and its v2.7 entry retains an unremoved drafting sentence. Both are corrected by the successor and neither is edited in place.
- **v2.8**, version DOI `10.5281/zenodo.22726480`, published 12 September 2026, superseding v2.7. It conforms the error-axis vocabulary at thirty sites including five section headings, restoring the terms the Critical Infrastructure variant has carried since February 2026; removes the last use of *tier* on the application axis at §2.2; writes the missing v2.6 revision entry and records when the §2.2 bridging clause entered the lineage; and repairs a sentence fragment in the fourth objective proposed to NIST at §11.1. It carries a second erratum notice naming the revision-history defects of v2.7. **No published record is edited**: a version DOI names a fixed text, and the successor's notice is the remedy for a fixed text that is wrong.
- **v2.9**, version DOI `10.5281/zenodo.23022762`, published 28 September 2026, superseding v2.8. It corrects the framework against the placement rule after an end-to-end reading of v2.8: §11.5 no longer exempts deterministic machine learning from the Bright Line; §2.1 states the premise a band-keyed obligation rests on (the facility's severity threshold at or below the band's floor — always at Highest, at Mid only where the facility sets it there), carried into §2.2, §11.1, §11.3 and §11.4; framing passages that keyed autonomy or architecture to the band are restated per action; §10 maps the grading schemes it cites to the bands, not the error tiers; the Bright Line Criteria are attributed to the author and their take-up by the ISAGCA Supplier Working Group; and the companion is cited as the published GenAI Risk in ICS V29. It carries a third erratum notice naming v2.7 and v2.8. **No published record is edited.**
- **Current version:** **v2.10**, version DOI `10.5281/zenodo.23121413`, 3 October 2026, superseding v2.9. It conforms the framework to the October 2026 Edition of the Foundational Definitions (`10.5281/zenodo.23117612`): scope of the Command Broker obligation is cited to FD-LD §4.3 at §2.2, §2.4, §11.1 and §11.5 rather than stated as generative AI; new §2.7 states that the error tiers and sample-size logic are built for generative behavior and that the framework does not cover non-generative in-scope components; §8 points to it. It carries a fourth erratum notice naming v2.7, v2.8 and v2.9. **No published record is edited.**
- **Related identifiers:**
  - *is identical to* → `https://scubanuke.github.io/publications/awb/Tiered_Assessment_Framework.pdf`
- **Keywords:** generative AI; industrial control systems; quality assurance; cognitive error; critical infrastructure; NQA-1; IEC 61508; ISA/IEC 62443; NIST AI RMF; Bright Line; FD-BL; FD-LD; Command Broker

**Description:**
A quality assurance methodology for cognitive errors in generative AI systems deployed in industrial
control environments. It establishes a tiered cognitive error model (safety-critical, quality-of-service
and compliance-driven), a testing methodology and statistical acceptance criteria, with assessment rigor
set by the application's criticality band. It is the cognitive-error layer of a two-layer hybrid quality
assurance architecture, paired with formal verification for deterministic infrastructure components.
Written against ASME NQA-1, NRC Regulatory Guides, NERC CIP, IEEE 1012, IEC 61508, ISA/IEC 62443 and the
NIST AI Risk Management Framework, with the intent of converting framework content into enforceable
standards. Placement of the Bright Line is governed by FD-BL, on the consequence of each action; scope of
the Command Broker obligation is governed by FD-LD.

---

## 2. BES Asset Nomenclature Specification

- **Title:** BES Asset Nomenclature Specification: A Comprehensive Framework for Bulk Electric System Asset Identification
- **Resource type:** Publication → Report
- **Version:** v1.1
- **Publication date:** 2026-08
- **Reconciliation status:** Unchanged by the FD-BL pass. Separately re-versioned to v1.1 (TOC removed) and published 30 Aug 2026 — version DOI `10.5281/zenodo.22178898`, superseding v1.0 (`10.5281/zenodo.21365015`). Mirror, Zenodo file and master are the same artifact.
- **Related identifiers:**
  - *is identical to* → `https://scubanuke.github.io/publications/awb/BES_Asset_Nomenclature_Specification.pdf`
- **Keywords:** bulk electric system; asset identification; nomenclature; control systems; protection systems; NERC; critical infrastructure

**Description:**
An identification framework for Bulk Electric System assets. Specifies human-comprehensible identifiers
that encode hierarchical relationships, spanning control system, computing platform, network
infrastructure, protection, and communication assets. Provides the common naming convention that
downstream assessment and supply-chain instruments assume.

---

## 3. UA Grid Defense: Cyber-Kinetic

- **Title:** UA Grid Defense: Cyber-Kinetic
- **Resource type:** Publication → Report
- **Version:** v1.0
- **Publication date:** 2026-06
- **Reconciliation status:** Unchanged.
- **Related identifiers:**
  - *is identical to* → `https://scubanuke.github.io/publications/papers/UA_Grid_Defense_Cyber_Kinetic.pdf`
- **Keywords:** Ukraine; grid defense; cyber-kinetic attack; electric infrastructure; design basis; military action

**Description:**
Analysis of Ukrainian grid defense under combined cyber and kinetic attack. Serves as the primary
evidentiary anchor for kinetic attack scenarios throughout the DBA-ES electric sector series.

*Note: the only document in the corpus carrying no DRAFT marker, and the most heavily cited.*

---

## 4. ERT Companion Proposal

- **Title:** ERT Companion Proposal: AI-Enhanced Evidence Request Tool — NERC CIP Compliance Automation Initiative
- **Resource type:** Publication → Preprint *(alternatively: Working paper)*
- **Version:** v5.3
- **Publication date:** 2026-03
- **Reconciliation status:** Unchanged.
- **Related identifiers:**
  - *is identical to* → `https://scubanuke.github.io/publications/awb/ERT_Companion_Proposal.pdf`
- **Keywords:** NERC CIP; compliance audit; evidence request tool; generative AI; regulatory automation; electric utilities

**Description:**
A pilot proposal for an AI-enhanced Evidence Request Tool supporting NERC CIP compliance audits. The
system automates population of the ERO Enterprise CIP ERT workbook rather than replacing it, providing
automated data extraction, traceable evidence packages, natural-language querying, and human-reviewed
narrative responses. The pilot uses a mock-audit approach with volunteer utility and Regional Entity
auditors before production deployment.

*Typed as a preprint: the proposal describes a pilot that has not yet run.*

---

## 5. SCRM Companion Agent

- **Title:** SCRM Companion Agent: AI-Enhanced Supply Chain Risk Management for Critical Infrastructure Protection
- **Resource type:** Publication → Preprint *(alternatively: Working paper)*
- **Version:** v1.0
- **Publication date:** 2026-03
- **Reconciliation status:** Unchanged.
- **Related identifiers:**
  - *is identical to* → `https://scubanuke.github.io/publications/awb/SCRM_Companion_Agent.pdf`
- **Keywords:** supply chain risk management; SBOM; HBOM; bulk power system; generative AI; multi-agent systems; procurement; vulnerability assessment

**Description:**
A multi-agent architecture for supply chain risk management in the bulk power system. Six specialized
generative AI agents integrate with existing procurement, inventory control, configuration management,
and operations/maintenance platforms to provide continuous hardware and software bill-of-materials
visibility across operational technology environments, reducing vulnerability assessment time from
weeks to minutes. Includes operational use cases, pilot structure, and governance framework.

*Typed as a preprint: describes a proposed deployment, not a delivered system.*

---

## 6. FD — Foundational Definitions, August 2026 Edition

- **Title:** FD — Foundational Definitions, August 2026 Edition
- **Resource type:** Publication → Report
- **Version:** August 2026 Edition
- **Publication date:** 2026-08-30
- **Version DOI:** `10.5281/zenodo.22181029` · **Concept DOI:** `10.5281/zenodo.22181028`
- **Status:** **PUBLISHED** 30 Aug 2026. Seven files; MD5s verified byte-identical to the mirror at
  `fd/` and to the production masters.
- **Related identifiers:**
  - *is referenced by* → `10.5281/zenodo.21813691` (TAF v2.6)
  - *is referenced by* → `10.5281/zenodo.21814883` (DBA-MA-SMR-FC1 v0.5)
  - Reciprocal *references* → `10.5281/zenodo.22181029` added to both of those records
    (metadata-only edit; no new version minted).
- **Keywords:** Bright Line; foundational definition; command broker; determinism; critical
  infrastructure; AI governance; ICS/OT

**Contents (six instruments plus front matter):**

| File | Instrument | Version |
|---|---|---|
| `00_FD_Foundational_Definitions_August_2026_Edition.pdf` | Front matter | August 2026 Edition |
| `01_FD-BL_The_Bright_Line_v0_3.pdf` | FD-BL — The Bright Line | v0.3 |
| `02_FD-LD_Layer_Decomposition_and_Determinism_v0_1.pdf` | FD-LD — Layer Decomposition and Determinism | v0.1 |
| `03_FD-EV_The_Envelope_v0_1.pdf` | FD-EV — The Envelope | v0.1 |
| `04_FD-BR_The_Broker_v0_1.pdf` | FD-BR — The Broker | v0.1 |
| `05_FD-BL-D1_Mode_of_Discharge_v0_3.pdf` | FD-BL-D1 — Mode of Discharge | v0.3 |
| `06_FD-BL-D2_Indication_Integrity_v0_2.pdf` | FD-BL-D2 — Indication Integrity | v0.2 |

**Note on the *is identical to* convention.** The five Batch 1 records each carry one
*is identical to* → mirror-URL row. That convention does not transfer to this record: it holds seven
files, so nothing is byte-identical to a single URL. The file-to-mirror mapping is carried in
`MANIFEST.csv` (series `fd`) instead.

**Which DOI to propagate.** The **version DOI** (`…22181029`) is the dated coherence claim — it is
what the citation block inside each of the seven PDFs prints, and what a conformed document should
cite when the claim is "reconciled against the August 2026 edition." The **concept DOI**
(`…22181028`) always resolves to the current edition and is what the publications index and
narrative references use.

---

## 7. FD — Foundational Definitions, September 2026 Edition

- **Title:** FD — Foundational Definitions, September 2026 Edition
- **Resource type:** Publication → Report
- **Version:** September 2026 Edition
- **Publication date:** 2026-09-27
- **Version DOI:** `10.5281/zenodo.23000686` · **Concept DOI:** `10.5281/zenodo.22181028` (shared with the August edition)
- **Status:** **PUBLISHED** 27 Sep 2026. Nine files: front matter, seven instruments, and FD-REG v0.21 as a dated companion. The form fields and file MD5s are in `ZENODO_DEPOSITS_BATCH_4.md`. The mirror is at `fd/september-2026-edition/`. All nine live-record MD5s were verified equal to the mirror on 27 Sep 2026.
- **Supersedes as current:** the August 2026 Edition (`10.5281/zenodo.22181029`), which is not withdrawn and remains citable for what it contains.

## 8. FD — Foundational Definitions, October 2026 Edition

- **Title:** FD — Foundational Definitions, October 2026 Edition
- **Resource type:** Publication → Report
- **Version:** October 2026 Edition
- **Publication date:** 2026-10-02
- **Version DOI:** `10.5281/zenodo.23117612` · **Concept DOI:** `10.5281/zenodo.22181028` (shared with the August and September editions)
- **Status:** **PUBLISHED**, reported by Tim on 3 Oct 2026 from the live record, which lists it as the current of three versions under the concept DOI. Nine files: front matter, seven instruments, and FD-REG v0.22 as a dated companion. The form fields and file MD5s are in `ZENODO_DEPOSITS_BATCH_5.md`. The mirror is at `fd/october-2026-edition/`. The live record's file list was checked on 3 Oct 2026 from Tim's screenshot: all nine names, MD5s and sizes match the sheet.
- **Supersedes as current:** the September 2026 Edition (`10.5281/zenodo.23000686`), which is not withdrawn and remains citable for what it contains.

## 9. FD — Foundational Definitions, November 2026 Edition

- **Title:** FD — Foundational Definitions, November 2026 Edition
- **Resource type:** Publication → Report
- **Version:** November 2026 Edition
- **Publication date:** 2026-10-19 (the date field; the record was published on 18 Oct 2026, one day ahead of the edition date, at the author's decision)
- **Version DOI:** `10.5281/zenodo.23401272` · **Concept DOI:** `10.5281/zenodo.22181028` (shared with the August, September and October editions)
- **Status:** **PUBLISHED** 18 Oct 2026, read from the live record, which lists it as the newest of four versions under the concept DOI. Ten files: front matter, eight instruments (FD-DBL v0.16 new as the eighth member), and FD-REG v0.33 as a dated companion. The form fields and file MD5s are in `ZENODO_DEPOSITS_BATCH_6.md`. Three files carried in the New Version draft from before the 17 October re-cut (front matter, FD-DBL v0.15, FD-REG v0.32) were caught on the file list and replaced before publishing; none of them was published. The mirror is at `fd/november-2026-edition/`. All ten live-record MD5s were verified equal to the mirror and to the production renders on 18 Oct 2026.
- **Supersedes as current:** the October 2026 Edition (`10.5281/zenodo.23117612`), which is not withdrawn and remains citable for what it contains.

---

## 10. CIKR Design Basis Examples, Edition 1 (November 2026)

- **Title:** CIKR Design Basis Examples, Edition 1 (November 2026). The live record was first published with a dash in place of the comma; the author was asked on 1 Nov 2026 to correct it by a metadata edit so that it matches the citation block printed in every file.
- **Resource type:** Publication → Report
- **Version:** Edition 1
- **Publication date:** 2026-11-01
- **Version DOI:** `10.5281/zenodo.23863986` · **Concept DOI:** `10.5281/zenodo.23863985`
- **Status:** **PUBLISHED** 1 Nov 2026, a first deposit. Forty-six PDFs, 13.1 MB, no source files: for each of fifteen sectors the sector framework, one facility class and one reference event, and for Energy also the Natural Gas Sector Framework. Rendered in Word from freeze copies of the masters named in Project 0's `CIKR_Edition_1_Freeze_Manifest`, with nothing added but the suggested-citation block; the masters' MD5s were confirmed unchanged after stamping. No use case is deposited. License CC BY 4.0. The mirror is at `cikr/edition-1/`, byte-identical to the uploaded renders, with forty-six `cikr` rows in `MANIFEST.csv`. The edition is the frozen source for the public site scubanuke/cikr-design-basis.

---

## 11. Defense-in-Depth Under Military Action (DBA-MA-DiD)

- **Title:** Defense-in-Depth Under Military Action (DBA-MA-DiD)
- **Resource type:** Publication → Report
- **Version:** v0.7 (current); v0.6 and v0.4 superseded
- **Publication date:** 2026-12-28 (v0.7); 2026-11-17 (v0.6); 2026-11-08 (v0.4)
- **Version DOI:** `10.5281/zenodo.25721453` (v0.7) · `10.5281/zenodo.24324434` (v0.6) · `10.5281/zenodo.24056933` (v0.4) · **Concept DOI:** `10.5281/zenodo.24056932`
- **v0.7:** deposited 28 Dec 2026 as a new version under the concept, on the author's ruling of that day and his reading of Section 2.2.4, the main text new since v0.6. One file, `DBA-MA-DiD_Defense_in_Depth.pdf`, 298,734 bytes, MD5 `8bbb86a68a37e73fe220fc12ce918481`, SHA-256 `7d61f8066ad88a58704a355841991fe1652b74faf931ebd1cbb1663dadead688`, 19 pages, rendered by LibreOffice from the stamped master. The live file was read back and matches. The master `DBA-MA-DiD_Defense_in_Depth_v0_7.docx` (Project 6 root) was stamped in its citation block, with a dated addition to its v0.7 revision entry, and has no version bump, by house practice: MD5 `bc41edec5a72998850366a577bf09eca` before the stamp, `cdf361ad4921b6cc2775f16f57de71fa` after. The Zenodo description adds a paragraph on what v0.7 changes.
- **v0.6:** deposited 17 Nov 2026 as a new version under the concept, on the author's reading of v0.6 on 16 November 2026, which cleared the gate of the 8 November ruling, and his instruction of 17 November 2026 to go ahead. One file, `DBA-MA-DiD_Defense_in_Depth.pdf`, 166,277 bytes, MD5 `cb3e69ae9ec26a52821da543daf6d47b`, 18 pages, rendered by LibreOffice from the stamped master. Version 0.5 was a working revision and was not deposited. The master `DBA-MA-DiD_Defense_in_Depth_v0_6.docx` (Project 6 root) was stamped in its citation block and has no version bump, by house practice: SHA-256 `25fe418c…e6b1` before the stamp, `02f4b04908efca2dcabb1705e0ebf9fbb22bd23636112dc76e0e925cf9fecc41` after. The Zenodo description adds that versions 0.1 to 0.3 and 0.5 were not deposited, and what v0.6 settles.
- **Status:** **PUBLISHED** 8 Nov 2026, a first deposit, on the author's ruling recorded in Project 0's `Determination_2026-11-08_Item_B4_Waits_for_the_Re-cut_and_DBA-MA-DiD_Is_Published_After_the_Author_Reads_It_v0_1` and his statement in a Project 6 session the same day that v0.4 was read and might be deposited. One file, `DBA-MA-DiD_Defense_in_Depth.pdf`, 158,325 bytes, MD5 `ee86b0b677ade7f02e7e9def3842e00f`, 17 pages, rendered by LibreOffice from the stamped master. The live-record MD5 was read back and equals the mirror. Versions 0.1 to 0.3 were working drafts and were not deposited. The master `DBA-MA-DiD_Defense_in_Depth_v0_4.docx` (Project 6 root) was stamped with the suggested-citation block before rendering and has no version bump, by house practice: SHA-256 `e1312b4a…7461` before the stamp, `879c403a6bb06cca508a6ad45261481528d10479bcfda6c5b2af56a027f33d4e` after.
- **License:** CC BY 4.0 · **Creator:** Roxey, Timothy E (ORCID `0009-0002-9482-8679`), Eclectic Technologies · **Publisher:** Eclectic Technologies · **Language:** English
- **Related identifiers:**
  - *is identical to* → `https://scubanuke.github.io/publications/dba-ma/DBA-MA-DiD_Defense_in_Depth.pdf`
  - *is referenced by* → `10.5281/zenodo.23863986` (CIKR Design Basis Examples, Edition 1). The forward *references* relation stands on the Edition 1 record to both versions, v0.4 (`10.5281/zenodo.24056933`) and v0.6 (`10.5281/zenodo.24324434`); Project 0 added the v0.6 relation by a metadata-only edit on 17 Nov 2026 and read both back from the live record. The Edition 1 files are unchanged.
- **Keywords:** defense in depth; critical infrastructure; military action; design basis; common-cause failure; correlated barriers; adversary-selected cutset; robust, diverse and independent; DBA-MA
- **Description:** states the method and its place as shared machinery, and closes: "The nuclear application, DBA-NUC-DiD (*Defense-in-Depth Under Military Action: Nuclear Sector Application*), is available on request." The application is named by designation and title only, as the author ruled.

---

## 12. DBA-W-FC2 — Distribution Pump Station

- **Title:** DBA-W-FC2 — Distribution Pump Station
- **Resource type:** Publication → Report
- **Version:** v0.7
- **Publication date:** 2026-11-11
- **Version DOI:** `10.5281/zenodo.24146826` · **Concept DOI:** not yet recorded; read it from the live record.
- **Status:** **PUBLISHED** 11 Nov 2026, a first deposit, on the author's determination of 10 November 2026 that the class is deposited on its own and that CIKR Edition 2 later carries whatever version then stands (recorded in `Return_Note_2026-11-10g_to_Project_10_Copied_to_Project_9_FD-LS_Is_Citable_Now_and_the_Pump_Station_Publishes_After_One_Revision`). One file, `DBA-W-FC2_Distribution_Pump_Station_v0_7.pdf`, 281,416 bytes, MD5 `d88fdd6bba26127011f4f4d667b0bc5c`, 22 pages, US Letter. The live-record MD5 was read back and equals the mirror. Rendered by LibreOffice, at the author's direction, from a deposit copy of the Project 9 master, with Times New Roman taken from the author's own system and embedded. The copy adds the suggested-citation block in Edition 1's form, and for rendering only it rebuilds the footer's right-aligned page number and sets the revision-history columns to the house widths; no text differs from the master. The master `DBA-W-FC2_Distribution_Pump_Station_v0_7.docx` (Project 9, `DBA-W Water Sector/`) is unchanged.
- **License:** CC BY 4.0 · **Creator:** Roxey, Timothy E (ORCID `0009-0002-9482-8679`), Eclectic Technologies · **Publisher:** Eclectic Technologies
- **Related identifiers:**
  - *references* → `10.5281/zenodo.23863986` (CIKR Design Basis Examples, Edition 1)
  - *references* → `10.5281/zenodo.23401272` (FD — Foundational Definitions, November 2026 Edition)
  - *is identical to* → `https://scubanuke.github.io/publications/cikr/DBA-W-FC2_Distribution_Pump_Station.pdf` — added by the author's metadata edit of 11 Nov 2026 and seen on the live record.
- **Keywords:** design basis; water sector; distribution pump station; critical infrastructure; military action; Bright Line; Command Broker; local sovereignty

---

## 13. DBA-VC — Vendor Companion to the DBA Series

- **Title:** DBA-VC: Vendor Companion to the DBA Series — AI and Command Broker Requirements
- **Resource type:** Publication → Technical note
- **Version:** v0.25 (current); v0.20 superseded
- **Publication date:** 2026-12-31 (v0.25); 2026-11 (v0.20)
- **Version DOI:** `10.5281/zenodo.25574468` (v0.25) · `10.5281/zenodo.24199026` (v0.20) · **Concept DOI:** `10.5281/zenodo.24199025`
- **v0.25:** published 31 Dec 2026 by the author as a new version under the concept, in the joint publication with CDPT, CSA, PQO, and *The July 2026 Controller Campaign*. One file, `DBA-VC_Vendor_Companion_v0_25.pdf`, 899,820 bytes, MD5 `297c3a06f47bcac8299917f2e1098997`, 59 pages. The live-record MD5 was read back the same day and equals the mirror. Its related identifiers are *references* → `10.5281/zenodo.24983663`, `10.5281/zenodo.25049997`, and `10.5281/zenodo.25570209`, and *is identical to* → the mirror. The Language field was empty at publication, where the deposit sheet says English; a metadata edit corrects it. The details below are those of v0.20.
- **Status:** **PUBLISHED** 13 Nov 2026, a first deposit (a search of Zenodo for "DBA-VC" found no earlier record). One file, `DBA-VC_Vendor_Companion_v0_20.pdf`, 462,713 bytes, MD5 `1bc85196fd71b09ad341ba13fcc7af40`, 52 pages, US Letter, rendered by LibreOffice from the stamped master with Times New Roman taken from the author's own system and embedded. The live-record MD5 was read back and equals the mirror, whose SHA-256 `12360c8a4dc23e81d7af0f8b60ca3b299f8ed3ba93b09ce789eab7f07ee13b6f` was read from the published site after the push of 13 Nov 2026; the mirror previously held a v0.8 render of 5 Aug 2026 (263,708 bytes). The master `DBA-VC_Vendor_Companion_v0_20.docx` (Project 8, Command Broker folder) was stamped with the suggested-citation block before rendering and has no version bump, by house practice: MD5 `cccdb65017f211aac8826e48738e0f93` before the stamp, `65f796bf61e2b882d18e7a956025a7c4` after. The deposit sheet is `claude/DBA-VC_Vendor_Companion_v0_20_Zenodo_Deposit_Sheet.md` in the Project 8 library.
- **License:** CC BY 4.0 · **Creator:** Roxey, Timothy E (ORCID `0009-0002-9482-8679`), Eclectic Technologies · **Publisher:** Eclectic Technologies, confirmed by Tim from the live record on 13 Nov 2026 · **Language:** English
- **Related identifiers:**
  - *references* → `10.5281/zenodo.23401272` (FD — Foundational Definitions, November 2026 Edition)
  - *references* → `10.5281/zenodo.23863986` (CIKR Design Basis Examples, Edition 1)
  - *is identical to* → `https://scubanuke.github.io/publications/command-broker/DBA-VC_Vendor_Companion.pdf`
- **Keywords:** Command Broker; Bright Line; design basis; industrial control systems; operational technology; generative AI; machine learning; AI governance; critical infrastructure; vendor requirements; product specification; human-in-the-loop; pre-approved action envelope; indication integrity; AI bill of materials; supply chain assurance; nuclear instrumentation and control; energy management systems

---

## 14. FD — Foundational Definitions, December 2026 Edition

- **Title:** FD — Foundational Definitions, December 2026 Edition
- **Resource type:** Publication → Report
- **Version:** December 2026 Edition
- **Publication date:** 2026-12-09
- **Version DOI:** `10.5281/zenodo.24983663` · **Concept DOI:** `10.5281/zenodo.22181028` (shared with the August, September, October and November editions)
- **Status:** **PUBLISHED** 8 Dec 2026 (evening), with the publication date field set to 2026-12-09, the edition date. Read from the live record the same evening: eleven files, all eleven MD5s equal to the mirror and the production renders. Eleven files: front matter, nine instruments (FD-AX v0.6 new as the ninth member, issued for comment), and FD-REG v0.56 as a dated companion. The form fields and file MD5s are in `ZENODO_DEPOSITS_BATCH_7.md`. The mirror is at `fd/december-2026-edition/`.
- **Supersedes as current:** the November 2026 Edition (`10.5281/zenodo.23401272`), which is not withdrawn and remains citable for what it contains.

---

## 15. CDPT — Common Device Population Triggers

- **Title:** CDPT: Common Device Population Triggers — A Sector-Neutral Requirement for Devices That Several Sectors Share
- **Resource type:** Publication → Technical note
- **Version:** v0.9
- **Publication date:** 2026-12-31
- **Version DOI:** `10.5281/zenodo.25570209` · **Concept DOI:** `10.5281/zenodo.25570208`
- **Status:** **PUBLISHED** 31 Dec 2026, a first deposit, by the author, with the four other documents of the joint publication. One file, `CDPT_Common_Device_Population_Triggers_v0_9.pdf`, 299,768 bytes, MD5 `c4a5c75aa64d67bccbb76cb0bf94fb23`, 13 pages. The live-record MD5 was read back the same day and equals the mirror at `command-broker/CDPT_Common_Device_Population_Triggers.pdf`. Held by Project 2, whose deposit sheet has the full form fields.
- **License:** CC BY 4.0 · **Creator:** Roxey, Timothy E (ORCID `0009-0002-9482-8679`), Eclectic Technologies · **Publisher:** Eclectic Technologies · **Language:** English

---

## 16. CSA — Change-Specific Authority

- **Title:** CSA: Change-Specific Authority — A Sector-Neutral Requirement That the Change Which Arrives Is the Change That Was Approved
- **Resource type:** Publication → Technical note
- **Version:** v0.4
- **Publication date:** 2026-12-31
- **Version DOI:** `10.5281/zenodo.25570334` · **Concept DOI:** `10.5281/zenodo.25570333`
- **Status:** **PUBLISHED** 31 Dec 2026, a first deposit, by the author, with the four other documents of the joint publication. One file, `CSA_Change-Specific_Authority_v0_4.pdf`, 330,074 bytes, MD5 `b677168d182a52d821654a55f71bee1c`, 15 pages. The live-record MD5 was read back the same day and equals the mirror at `command-broker/CSA_Change-Specific_Authority.pdf`. Held by Project 2, whose deposit sheet has the full form fields.
- **License:** CC BY 4.0 · **Creator:** Roxey, Timothy E (ORCID `0009-0002-9482-8679`), Eclectic Technologies · **Publisher:** Eclectic Technologies · **Language:** English

---

## 17. PQO — Protection Qualification and Operability

- **Title:** PQO: Protection Qualification and Operability — A Sector-Neutral Requirement That Every Protection a Facility Relies On Is Shown Fit for the Conditions It May Meet and Shown In Service
- **Resource type:** Publication → Technical note
- **Version:** v0.2
- **Publication date:** 2026-12-31
- **Version DOI:** `10.5281/zenodo.25570440` · **Concept DOI:** `10.5281/zenodo.25570439`
- **Status:** **PUBLISHED** 31 Dec 2026, a first deposit, by the author, with the four other documents of the joint publication. One file, `PQO_Protection_Qualification_and_Operability_v0_2.pdf`, 288,664 bytes, MD5 `2113ecfa7017cf4249f7db1278993224`, 10 pages. The live-record MD5 was read back the same day and equals the mirror at `command-broker/PQO_Protection_Qualification_and_Operability.pdf`. Held by Project 2, whose deposit sheet has the full form fields.
- **License:** CC BY 4.0 · **Creator:** Roxey, Timothy E (ORCID `0009-0002-9482-8679`), Eclectic Technologies · **Publisher:** Eclectic Technologies · **Language:** English

---

## 18. DBA-W-RE-1 — The July 2026 Controller Campaign

- **Title:** DBA-W-RE-1: The July 2026 Controller Campaign — Characterization Against the Water Sector Design Basis
- **Resource type:** Publication → Report
- **Version:** v1.3, public edition
- **Publication date:** 2026-12-31
- **Version DOI:** `10.5281/zenodo.25570592` · **Concept DOI:** `10.5281/zenodo.25570591`
- **Status:** **PUBLISHED** 31 Dec 2026, a first deposit, by the author, with the four other documents of the joint publication. One file, `DBA-W-RE-1_July_2026_Controller_Campaign_v1_3_Public_Edition.pdf`, 559,013 bytes, MD5 `6fc04c76f91d600a1794e64306d8b325`, 32 pages. The live-record MD5 was read back the same day and equals the mirror at `cikr/DBA-W-RE-1_July_2026_Controller_Campaign.pdf`. Held by Project 11, whose deposit sheet has the full form fields.
- **License:** CC BY 4.0 · **Creator:** Roxey, Timothy E (ORCID `0009-0002-9482-8679`), Eclectic Technologies · **Publisher:** Eclectic Technologies · **Language:** English

---

## Reconciliation re-versions (post-conformance)

These deposits carry content the reconciliation **changed**, so each needs a **new version** published
under its **existing concept DOI** (the concept DOI is stable; Zenodo mints a fresh version DOI on upload).
The regenerated PDFs are already in the `publications` repo at the paths below.

| Document | Existing concept DOI | Prior version DOI | Status | PDF |
|---|---|---|---|---|
| Tiered Assessment Framework → **v2.6** | `10.5281/zenodo.21363865` | `10.5281/zenodo.21363866` | **DONE** — published, version DOI `10.5281/zenodo.21813691` | `awb/Tiered_Assessment_Framework.pdf` |
| Tiered Assessment Framework → **v2.7** | `10.5281/zenodo.21363865` | `10.5281/zenodo.21813691` | **DONE** — published, version DOI `10.5281/zenodo.22726006` | `awb/Tiered_Assessment_Framework.pdf` |
| Tiered Assessment Framework → **v2.8** | `10.5281/zenodo.21363865` | `10.5281/zenodo.22726006` | **DONE** — published 12 September 2026, version DOI `10.5281/zenodo.22726480`; vocabulary conformance and revision-history repair | `awb/Tiered_Assessment_Framework.pdf` |
| Tiered Assessment Framework → **v2.9** | `10.5281/zenodo.21363865` | `10.5281/zenodo.22726480` | **DONE** — published 28 September 2026, version DOI `10.5281/zenodo.23022762`; placement-rule correction after an end-to-end read | `awb/Tiered_Assessment_Framework.pdf` |
| Tiered Assessment Framework → **v2.10** | `10.5281/zenodo.21363865` | `10.5281/zenodo.23022762` | **DONE** — published 3 October 2026, version DOI `10.5281/zenodo.23121413`; October 2026 Edition conformance (scope by FD-LD §4.3, coverage limit §2.7), successor with erratum naming v2.7–v2.9 | `awb/Tiered_Assessment_Framework.pdf` |
| SMR Facility-Class Design Basis — DBA-MA-SMR-FC1 → **v0.5** | `10.5281/zenodo.21430410` | `10.5281/zenodo.21430411` | **DONE** — published, version DOI `10.5281/zenodo.21814883` | `dba-ma-smr/DBA-MA-SMR-FC1_SMR_Facility_Class_Design_Basis.pdf` |
| SMR Facility-Class Design Basis — DBA-MA-SMR-FC1 → **v0.9** | `10.5281/zenodo.21430410` | `10.5281/zenodo.21814883` | **DONE** — published 12 September 2026, version DOI `10.5281/zenodo.22730040`; carries the 3 September placement correction to the published layer. Versions 0.6–0.8 were working revisions and were not deposited. | `dba-ma-smr/DBA-MA-SMR-FC1_SMR_Facility_Class_Design_Basis.pdf` |
| SMR Facility-Class Design Basis — DBA-MA-SMR-FC1 → **v0.10** | `10.5281/zenodo.21430410` | `10.5281/zenodo.22730040` | **DONE** — published 3 October 2026, version DOI `10.5281/zenodo.23121885`; successor to v0.9 with an erratum, conformed to the October 2026 Edition of the Foundational Definitions. One file, `DBA-MA-SMR-FC1_v0_10.pdf`, MD5 `c69a57941e407fc8defec2e44c3bca60`. Recorded here and mirrored 16 October 2026; the deposited file's own citation block reads "not yet deposited", as it was not stamped before upload. | `dba-ma-smr/DBA-MA-SMR-FC1_SMR_Facility_Class_Design_Basis.pdf` |
| SMR Facility-Class Design Basis — DBA-MA-SMR-FC1 → **v0.11** | `10.5281/zenodo.21430410` | `10.5281/zenodo.23121885` | **DONE** — published 16 October 2026, version DOI `10.5281/zenodo.23420367`, reported by Tim. Adds §8.3 Proposed Reference Events (Fukushima Daiichi, conferred as DBA-NUC-RE-2); citation block stamped, now naming v0.10 as superseded. File `DBA-MA-SMR-FC1_v0_11.pdf`, MD5 `bb08367aeb0c286f97062b1eb7f9fa12`, 387,193 bytes. | `dba-ma-smr/DBA-MA-SMR-FC1_SMR_Facility_Class_Design_Basis.pdf` |
| DBA-MA International Framework (L1) → **v2.2** | `10.5281/zenodo.22944854` | `10.5281/zenodo.22944855` | **DONE** — published 16 October 2026, version DOI `10.5281/zenodo.23420400`, reported by Tim. Adds Conferred Reference Events (DBA-NUC-RE-1 Zaporizhzhia, DBA-NUC-RE-2 Fukushima Daiichi); v2.1 was not deposited. File `L1_DBA-MA_IAEA_Framework_v2_2.pdf`, MD5 `b6f120161b8251c1df9dac5424db9ad0`, 210,222 bytes. | `dba-ma/L1_DBA-MA_IAEA_Framework.pdf` |
| BES Asset Nomenclature Specification → **v1.1** | `10.5281/zenodo.21365014` | `10.5281/zenodo.21365015` | **DONE** — published 30 Aug 2026, version DOI `10.5281/zenodo.22178898`; TOC removed, placeholder replaced with the real DOI | `awb/BES_Asset_Nomenclature_Specification.pdf` |

**Per-version steps (Zenodo UI — manual):** open the concept DOI → **New version** → reserve the version
DOI → confirm the citation block in the source reflects the reserved DOI → upload the regenerated PDF →
publish. Record the new version DOI in the table below.

---

## Reserved DOIs — fill in and return

| Document | Reserved version DOI | Concept DOI (after publish) |
|---|---|---|
| Tiered Assessment Framework v2.5 | 10.5281/zenodo.21363866 | 10.5281/zenodo.21363865 |
| BES Asset Nomenclature Specification v1.0 | 10.5281/zenodo.21365015 | 10.5281/zenodo.21365014 |
| UA Grid Defense: Cyber-Kinetic v1.0 | 10.5281/zenodo.21365171 | 10.5281/zenodo.21365170 |
| ERT Companion Proposal v5.3 | 10.5281/zenodo.21365218 | 10.5281/zenodo.21365217 |
| SCRM Companion Agent v1.0 | 10.5281/zenodo.21365262 | 10.5281/zenodo.21365261 |
| SCRM Companion Agent v1.2 | 10.5281/zenodo.22772172 | 10.5281/zenodo.21365261 |
| **TAF v2.6 — reconciliation re-version** | 10.5281/zenodo.21813691 | 10.5281/zenodo.21363865 |
| **DBA-MA-SMR-FC1 v0.5 — reconciliation re-version** | 10.5281/zenodo.21814883 | 10.5281/zenodo.21430410 |
| **BES v1.1 — TOC-removal re-version** | 10.5281/zenodo.22178898 | 10.5281/zenodo.21365014 |
| **TAF v2.7 — placement/derivation re-version** | 10.5281/zenodo.22726006 | 10.5281/zenodo.21363865 |
| **TAF v2.8 — vocabulary and revision-history re-version** | 10.5281/zenodo.22726480 | 10.5281/zenodo.21363865 |
| **TAF v2.9 — placement-rule correction re-version** | 10.5281/zenodo.23022762 | 10.5281/zenodo.21363865 |
| **The Asset and the Target v0.13 — DBA-MA-DiD v0.2 conformance re-version** | 10.5281/zenodo.23017306 | 10.5281/zenodo.22818331 |
| **Predictive UFLS Ride-Through v0.8 — October 2026 Edition (FD-LS) successor with erratum** | 10.5281/zenodo.23122842 | 10.5281/zenodo.22818437 |
| **The Asset and the Target v0.14 — October 2026 Edition (FD-LS) successor with erratum** | 10.5281/zenodo.23122903 | 10.5281/zenodo.22818331 |
| **DBA-VC Vendor Companion v0.20 — first deposit** | 10.5281/zenodo.24199026 | 10.5281/zenodo.24199025 |
| **The Asset and the Target v0.15 — citation-form re-version (UFLS pointer no longer names a version)** | 10.5281/zenodo.23439583 | 10.5281/zenodo.22818331 |
| **Keeping the Lights On v0.10 — conformance to the 3 October corrections and DBA-MA-DiD v0.2** | 10.5281/zenodo.23439566 | 10.5281/zenodo.22818371 |
| **Fuel Cell Technologies v0.5 — islanding requirement conformed to the 3 October corrections** | 10.5281/zenodo.23439556 | 10.5281/zenodo.22818384 |
| **Predictive UFLS Ride-Through v0.8 — re-issue with its own version DOI on the cover (text unchanged from 23122842)** | 10.5281/zenodo.23439571 | 10.5281/zenodo.22818437 |
| **CIKR Design Basis Examples, Edition 2 — new version of the Edition 1 record — PUBLISHED 21 Nov 2026, 32 files** | 10.5281/zenodo.24427984 | 10.5281/zenodo.23863985 |
| **CIKR Design Basis Reference Events: Lifelines, Edition 2 — first deposit — PUBLISHED 21 Nov 2026** | 10.5281/zenodo.24428021 | 10.5281/zenodo.24428020 |
| **CIKR Design Basis Reference Events: Public Safety and Government, Edition 2 — first deposit — PUBLISHED 21 Nov 2026** | 10.5281/zenodo.24428031 | 10.5281/zenodo.24428030 |
| **CIKR Design Basis Reference Events: Industry and Economy, Edition 2 — first deposit — PUBLISHED 21 Nov 2026** | 10.5281/zenodo.24428038 | 10.5281/zenodo.24428037 |
| **CIKR Design Basis Examples, Edition 3 — new version of the Edition 1 record — PUBLISHED 10 Dec 2026, 39 files** | 10.5281/zenodo.25049997 | 10.5281/zenodo.23863985 |
| **CIKR Design Basis Reference Events: Lifelines, Edition 3 — new version — PUBLISHED 10 Dec 2026, 59 files** | 10.5281/zenodo.25050423 | 10.5281/zenodo.24428020 |
| **CIKR Design Basis Reference Events: Public Safety and Government, Edition 3 — new version — PUBLISHED 10 Dec 2026, 45 files** | 10.5281/zenodo.25050441 | 10.5281/zenodo.24428030 |
| **CIKR Design Basis Reference Events: Industry and Economy, Edition 3 — new version — PUBLISHED 10 Dec 2026, 50 files** | 10.5281/zenodo.25050466 | 10.5281/zenodo.24428037 |
| **CIKR Design Basis Reference Events: Nuclear Reactors, Materials and Waste, Edition 3 — first deposit — PUBLISHED 10 Dec 2026, 19 files** | 10.5281/zenodo.25050599 | 10.5281/zenodo.25050598 |

Once the version DOIs are reserved, the citation block goes into each Word source, the PDFs are
exported once, uploaded to the reserved deposits, and published.

**3 October 2026.** Predictive UFLS Ride-Through v0.8 and The Asset and the Target v0.14 published the same day and mirrored at their existing paths. Each mirror file is byte-identical to its Zenodo file (md5 `b181cdc55f03a3d41b695f5308de3f54` and `d3d37a5ddcd25b0646e763a8b39dc9b7`, read from the Zenodo records API). Both PDFs were exported before the version DOIs were stamped into the masters, so each deposited cover prints its concept DOI rather than its version DOI. The concept DOI resolves correctly, and the masters were returned to the deposited text so that master and deposit agree; the version DOIs are recorded here and on the site cards.

**17 October 2026.** The Asset and the Target v0.15, Keeping the Lights On v0.10 and Fuel Cell v0.5 published as new versions, and mirrored at their existing paths. Predictive UFLS Ride-Through v0.8 was deposited a second time (10.5281/zenodo.23439571) after a session wrongly read the 3 October deposit as missing; the author kept it as the current v0.8, with a record description identifying it as a re-issue of 10.5281/zenodo.23122842 whose cover prints its own version DOI and whose text is unchanged. The mirror serves the re-issue. All four PDFs were exported with LibreOffice embedding Times New Roman, since Acrobat is no longer available, and the four Word masters carry both concept and version DOIs on their covers.

**21 November 2026.** Four version DOIs reserved for CIKR Edition 2, in drafts 24427984, 24428021, 24428031 and 24428038, by Project 0 on the author's instruction. Nothing is published. The record list and the files are in Project 0's `CIKR_Edition_2_Freeze_Manifest` v0.6. Do not link any of the four until its record publishes, because a reserved DOI does not resolve.

**21 November 2026 (evening).** CIKR Edition 2 published in four records, the collections first and the Edition 1 record last: Lifelines 10.5281/zenodo.24428021 (concept 24428020, 37 files), Public Safety and Government 10.5281/zenodo.24428031 (concept 24428030, 44 files), Industry and Economy 10.5281/zenodo.24428038 (concept 24428037, 50 files), and CIKR Design Basis Examples, Edition 2 10.5281/zenodo.24427984 under concept 10.5281/zenodo.23863985 (32 files, the latest version). Before publication, every file on Zenodo was checked against Project 0's `Edition_2_Freeze_Index` v0.2 by name and MD5. Mirror at `cikr/edition-2/` to follow.

**27 November 2026.** *Governing Generative AI in Critical Infrastructure Control* v0.9, the first public version, posted for comment, published by the author as a working paper: version DOI 10.5281/zenodo.24515264, concept DOI 10.5281/zenodo.24515263, CC BY 4.0, one file. Mirrored at `papers/Governing_Generative_AI_in_Critical_Infrastructure_Control.pdf`, byte-identical to the Zenodo file (md5 `f717c8c2d2d20c2fbc09a73dbf855c68`, 482,919 bytes), with a new index group "the regime document" and a MANIFEST row. Held by Project 2.

**8 December 2026.** Version DOI 10.5281/zenodo.24983663 reserved by the author on the New Version draft of the FD edition record, for *FD — Foundational Definitions, December 2026 Edition*, dated 9 December 2026. Eleven files staged at `fd/december-2026-edition/` and listed in `ZENODO_DEPOSITS_BATCH_7.md`. Not yet published; do not link the DOI as live until it is.

**8 December 2026 (evening).** *FD — Foundational Definitions, December 2026 Edition* published by the author: version DOI 10.5281/zenodo.24983663, concept DOI 10.5281/zenodo.22181028, publication date 2026-12-09. Eleven files, checked against the mirror at `fd/december-2026-edition/` by MD5: all match. The record's Version field reads "v0.2" where the form called for "December 2026 Edition"; a metadata edit, not a new version, corrects it.

**10 December 2026.** CIKR Edition 3 published by the author in five records, the collections first and the Edition 1 record last: Nuclear Reactors, Materials and Waste 10.5281/zenodo.25050599 (a new record, concept 10.5281/zenodo.25050598, 19 files), Lifelines 10.5281/zenodo.25050423 (59 files), Public Safety and Government 10.5281/zenodo.25050441 (45 files), Industry and Economy 10.5281/zenodo.25050466 (50 files), and CIKR Design Basis Examples, Edition 3 10.5281/zenodo.25049997 under concept 10.5281/zenodo.23863985 (39 files, the latest version). Each new version carries its Edition 2 files forward except the seven Edition 3 supersedes. Before publication, every draft was checked against Project 0's `Edition_3_Freeze_Index` v0.2 by name and MD5. The mirror is at `cikr/edition-3/`: all 212 files the five records hold, flat, as `cikr/edition-2/` is, each byte-identical to its Zenodo file. The record list is in Project 0's `CIKR_Edition_3_Freeze_Manifest` v0.6.

**12 December 2026.** *Governing Generative AI in Critical Infrastructure Control* v1.0, comment taken in, published by the author as a new version under concept DOI 10.5281/zenodo.24515263: version DOI 10.5281/zenodo.25125885, publication date 2026-12-12, one file (`Governing_Generative_AI_in_Critical_Infrastructure_Control_Master_Draft_v1_0.pdf`, 149 pages). Mirrored at `papers/Governing_Generative_AI_in_Critical_Infrastructure_Control.pdf`, replacing v0.9, byte-identical to the Zenodo file (md5 `0d17dfdcdacd124da884978df24a242c`, 1,167,183 bytes). The index card and MANIFEST row move to v1.0, and the v0.9 pin stays on the card. Held by Project 2.

**31 December 2026.** Six records published by the author and read back from the live records the same day: CDPT v0.9 (10.5281/zenodo.25570209), CSA v0.4 (10.5281/zenodo.25570334), PQO v0.2 (10.5281/zenodo.25570440), *The July 2026 Controller Campaign* v1.3, public edition (10.5281/zenodo.25570592), *Vendor Companion* v0.25 (10.5281/zenodo.25574468), and *Governing Generative AI in Critical Infrastructure Control* v1.1. The first five are in §13 and §15 to §18.

**31 December 2026.** *Governing Generative AI in Critical Infrastructure Control* v1.1, open for comment, published by the author as a new version under concept DOI 10.5281/zenodo.24515263: version DOI 10.5281/zenodo.25721903, publication date 2026-12-31, one file (`Governing_Generative_AI_in_Critical_Infrastructure_Control_Master_Draft_v1_1.pdf`, 143 pages). Mirrored at `papers/Governing_Generative_AI_in_Critical_Infrastructure_Control.pdf`, replacing v1.0, byte-identical to the Zenodo file (md5 `b6396f3567dd604913a557e2acaa1af6`, 1,120,609 bytes). The index card and MANIFEST row move to v1.1, a README row is added, and the v1.0 and v0.9 pins stay on the card. Held by Project 2.
