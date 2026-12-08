# SP800Project build and PDF review

Revision: 0.3.7. Date: December 7, 2026. Owner: A. Crone. Next document revision: 0.3.8.

## Story edits

Applied owner priorities: US-004 Should, US-005 Must, US-006 Must, US-007 Should, US-008 Would. Removed Draft stakeholder need from US-004 through US-007 and the equivalent Draft need prefix from US-008, retaining its OMS TBDs. Updated the reminder to acknowledge assigned story priorities. Requirements priorities are unchanged. Updated current document revision, numbering note, linked history and material prompt log.

## Build check

All six portable-toolchain commands passed in DevFTDI245RReviewBuild: pdflatex, bibtex, makeglossaries, makeindex, pdflatex, pdflatex. Final PDF: 193 pages. No TeX errors, warnings, undefined references, duplicate labels or overfull boxes in final log; existing underfull spacing messages remain. All 2,561 internal GoTo links resolve.

## Source and PDF checks

Exact row comparison confirms only the requested draft-label removals and priority assignments within US-004 through US-008: IDs, capabilities, contexts, acceptance questions and requirement links are preserved. SHA-256 comparison confirms only UserStories, DevelopmentPlan, Manual, DocumentHistory and AIPromptLog authored sources changed. All requirement, trace, verification, validation and evidence sources are unchanged.

Visually inspected the story register and updated reminder on printed pages 20-23, numbering note on page 11, and new history row on page 159. Repeated table headings and intact story rows are readable without clipping or overlap. Validation remains Pending and evidence Not collected. Story priorities do not establish product implementation, validation or gate acceptance. No version-control actions or deferred tasks performed.

## Delivery

Reviewed PDF and final log copied to the F: project root and workspace outputs. Pre-edit source backup: outputs/DevFTDI245RBeforeStoryPriorities.zip.