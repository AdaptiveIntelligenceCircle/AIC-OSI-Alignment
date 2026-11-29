# 02 – Mapping to the OSI Open Source Definition

**Tone:** Directional and under-claim. This is not a compliance matrix or certification evidence.

---

## Important framing

The Open Source Definition (OSD) published by the Open Source Initiative is a widely referenced set of criteria for what qualifies as open-source software.

AIC does **not** claim that every component has been formally evaluated against the OSD by OSI or any third party.  
This document only records a high-level, self-assessed mapping of current public practices.

Readers should always inspect the actual license files and source repositories.

---

## High-level mapping

| OSD-related theme                         | AIC current posture (high-level)                          | Notes / limitations                                      |
|-------------------------------------------|-----------------------------------------------------------|----------------------------------------------------------|
| Source code availability                  | Public repositories on GitHub under open licenses         | Not every internal experiment is necessarily public     |
| Freedom to redistribute                   | GPL-3.0 (and related notices) generally permits this      | Downstream obligations of GPL still apply               |
| Freedom to create derivative works        | Permitted under GPL-3.0 terms                             | Copyleft conditions must be respected                   |
| Integrity of the author's source          | AIC does not generally restrict modified versions from carrying a different name/version | Standard open-source practice                          |
| No discrimination against persons/groups  | No such discrimination in licenses used                   | Social / community norms are separate matters           |
| No discrimination against fields of endeavor | Licenses do not restrict fields of use                  | Ethical-use discussion exists as project norms, not as additional license clauses that contradict OSD |
| Distribution of license                   | License text is included in repositories                  | Users must still locate and read it                     |
| License must not be specific to a product | GPL-3.0 is not product-specific                           | —                                                       |
| License must not restrict other software  | GPL-3.0 does not place restrictions on unrelated software | —                                                       |
| License must be technology-neutral        | GPL-3.0 is technology-neutral                             | —                                                       |

---

## Key clarifications

1. **Self-assessment only**  
   The table above is AIC’s internal reading of its own public practices. It is not an OSI determination.

2. **Project norms vs. license terms**  
   AIC maintains additional project norms (under-claim, Non-Capture, Ethical-from-kernel, reluctance toward certain commercial capture patterns). These are governance and cultural expectations. They are not presented as extra license conditions that would make the software non-open.

3. **Copyleft choice**  
   AIC’s frequent use of GPL-3.0 is a deliberate choice favoring reciprocal openness. This is compatible with the Open Source Definition; it is simply a stronger form of reciprocity than permissive licenses.

4. **Incomplete coverage**  
   Some exploratory or early-stage materials may not yet have consistent licensing or documentation. This repository does not claim uniform perfection across every file.

---

## What this mapping does not mean

- It does not mean AIC is OSI-approved.
- It does not mean every repository has been audited for OSD compliance.
- It does not guarantee that downstream users will automatically satisfy all legal requirements in their jurisdictions.
- It does not replace reading the license text.