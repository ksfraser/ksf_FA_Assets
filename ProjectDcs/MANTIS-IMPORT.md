# MANTIS-IMPORT — Imported Mantis items for ksf_FA_Assets

**Repo:** `ksf_FA_Assets`  
**Source:** Mantis — https://fhsws002.ksfraser.com/infra/software-devel/mantis/  
**Source project(s):** Frontaccounting  
**Imported:** 2026-12-08 by opencode  
**Items:** 1 total (1 active, 0 resolved historical) — Idea 1

> **Import log, not a spec.** Each entry preserves the original Mantis id for traceability (source of truth). Items may be stale and/or superseded by newer requirements or code — verify before implementing, then mint a formal `BR-/FR-/UT-` doc (see AGENTS_ARCH.md) and link it back here.

**Legend:** BR=Business Requirement · FR=Functional Requirement · IDEA=idea/proposal · BUG=defect · HOWTO=developer note · UT/FT/AT=tests · MOD=module/architecture.  
**Disposition:** *Active* = needs assessment · *Historical* = resolved in Mantis · *Already documented* = existing ProjectDcs file(s) cover it.

## Ideas / Proposals

### Mantis #0000037 — Temporary Loan module
- **Type:** Idea (IDEA)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000037 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=37
- **Source project:** Frontaccounting
- **Note:** Loan module (candidate; asset tracking).
- **Disposition:** Active — verify against current code (may be superseded)

> Record stock_id against a CRM entity
> 
> Generate a loan card similar to invoice (include replacement cost...) with the date, what is being loaned, length of loan (per item?), monthly fee for loan
> 
> Generate (recurring) invoices for loan
> 
> Email and Print loan card
> 
> Terms and conditions of Loan i.e. return clean same shape as borrow.
> 
> Have the ability to draw against either a CAPITAL GL or Stock GL.

## Promoted requirement docs (individual files)

Minted per AGENTS.md (one requirement per file). Each doc carries the
Mantis source link and points back to this import log.

| Mantis | Type | Doc |
|---|---|---|
| [#0000037](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=37) | UC | [`UC-AS-001-temporary-loan-module.md`](UC-AS-001-temporary-loan-module.md) |
