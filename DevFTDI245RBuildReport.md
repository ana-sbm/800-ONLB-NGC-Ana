# SP800Project 0.4.2 review build

## Project application

December 12, 2026. Applied the package to the project after verifying all six original and candidate SHA-256 hashes. The packaged application script backed up the replaced files in DevFTDI245RBefore042-20261212-141000. All six applied source hashes and all nine protected source hashes passed after the complete Windows PowerShell build.

The rebuilt 233-page PDF matches the reviewed PDF after normalizing its timestamps and file ID. All rendered pages match at 48 dpi. Visual inspection of PDF pages 1 and 98–103 found no clipping or overlap. The final log contains no LaTeX warnings, errors or overfull boxes. Existing underfull messages remain. TBDs and Pending statuses were preserved.

## Original package review

December 12, 2026. Prepared in the writable chat workspace. The current sandbox denied the first F: write; all six affected F: sources remain byte-for-byte unchanged. Applying this reviewed candidate to F: is outstanding.

## Changes

Figure 9.1 (printed page 82, PDF page 99) includes direct dashed AcquisitionSession-to-IFtdiSource and AcquisitionSession-to-IRecordingSink dependencies labeled open()/close(). Qualifier annotations identify application assembly as creator and owner of one qualifier per session, session/worker borrowing, and release only after workers settle and all borrowers release access. All nine class/interface definitions and existing IDs are retained. Figure 9.2 remains a focused detail; surrounding prose, revision metadata, history and prompt log are aligned. Next revision is 0.4.3.

## Build check

All six commands passed: pdflatex, bibtex, makeglossaries, makeindex, pdflatex, pdflatex. Used the existing F: portable toolchain with all generated outputs confined to the writable review copy. Final PDF: 233 pages. No errors, LaTeX warnings, undefined references, duplicate labels or overfull boxes. Existing underfull messages remain. The diagram is scaled to the landscape text width after the initial build identified an oversized float.

## PDF and consistency checks

All 3,271 internal GoTo links resolve. Visually inspected 12 rendered pages, including Figure 9.1 at full size, the responsibility-register pages, companion diagram, startup sequence, title/version, history and prompt record. No clipping or overlap was found on these inspected pages. All new connectors are orthogonal. This is targeted self-review, not independent review or the deferred whole-document pagination audit.

SHA256 checks confirm that Requirements, UserStories, UseCases, Tests, Verification, Validation, TestEvidence, Traceability and ProcessView are byte-for-byte unchanged. Product checks remain Pending/Not executed, evidence remains Not collected, unresolved choices remain TBD. No runtime implementation, SDK/hardware tests, stakeholder validation or version-control actions were performed. Historical source citations are unchanged; no migration of historical facts to a different manual revision was attempted.

## Application

The package contains exactly six changed sources, the reviewed PDF/log, a unified diff and a hash manifest. The optional PowerShell application script checks all six original source hashes before writing, backs up replaced files, and copies the candidate without any Git operations. Run it only with ordinary write access to the named F: project directory. Applying to F: has not yet been performed by Codex.
