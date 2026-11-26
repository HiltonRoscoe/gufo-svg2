# Clause-to-phase map

Scalable Vector Graphics (SVG) 2, W3C Candidate Recommendation Snapshot, 6 October 2026. The catalog pin is `https://www.w3.org/TR/2026/CR-SVG2-20261006/`. The pinned copy is `references/CR-SVG2-20261006.html`. No corrigendum of that snapshot is in force.

**Stop.** This pin is a Candidate Recommendation. The date is recorded here. SVG 2 is not axiomatized. No domain class is declared. No leaf is opened. Switching the pin to an older Recommendation would be a board edit, and this repository does not make that edit.

SVG 1.1 Second Edition, 16 August 2011 (`https://www.w3.org/TR/2011/REC-SVG11-20110816/`), is a Recommendation in the member list. It is not tracks. It is not encoded. SVG Tiny 1.2, 22 December 2008, and SVG 1.0, 4 September 2001, are members and are not tracks. They are not encoded.

Namespace `https://hiltonroscoe.com/ns/gufo/svg2#`. Prefix `svg2`. Those are the values `board:namespace` and `board:turtlePrefix` already assign.

## How this ontology refers to others

The spine imports gUFO and markup only. Publication, formal language, constraint, violation, amends, and alignsWith stay in `https://hiltonroscoe.com/ns/gufo/markup#`.

Appendix E.1 of the pinned Candidate Recommendation names one dated edition for each queue edge. The bibliography URL is an undated short IRI. The entry still names the dated edition, so that IRI is not a "latest version" edition. The strings match when they name the same document, the same edition, and the same date. T2 does not apply, so these rows are not citations of a different edition. T5 would be decided before an axiom of an SVG class. This repository stops before any class, so it does not `owl:import` the owner and it does not state `markup:alignsWith`.

| Document | Cited edition | Modeled edition | Row |
|---|---|---|---|
| XML 1.0 | XML 1.0 (Fifth Edition), 26 November 2008 | XML 1.0 Fifth Edition, 26 November 2008, at `https://hiltonroscoe.com/ns/gufo/xml#` | Editions match. Not T2. Not imported. |
| Namespaces in XML 1.0 | Namespaces in XML 1.0 (Third Edition), 8 December 2009 | Namespaces in XML 1.0 Third Edition, 8 December 2009, at `https://hiltonroscoe.com/ns/gufo/xmlns#` | Editions match. Not T2. Not imported. |
| XLink 1.1 | XML Linking Language (XLink) Version 1.1, 6 May 2010 | XML Linking Language (XLink) Version 1.1, 6 May 2010, at `https://hiltonroscoe.com/ns/gufo/xlink#` | Editions match. Not T2. Not imported. |

The remainder of Appendix E.1 is incorporated by that Candidate Recommendation and is not carried into an import, a citation individual, or a class. This stop is before that work.

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | None. The spine declares no domain class. The Candidate Recommendation of 6 October 2026 is recorded here and is not axiomatized. |

The leaf enumeration is `ontology/clauses.ttl`. Coverage is `ontology/coverage.ttl`. Neither file has a leaf. `ontology/extracted-manifest.txt` and `ontology/provisions.tsv` are the re-extraction of the pinned file. They are not a clause-to-class map.

## Leaf rules

- A numbered section with no child section is a leaf. None are opened while this pin stays a Candidate Recommendation.
- Status would be `encoded`, `shacl-encoded`, `term-encoded`, `regex-encoded`, `recorded`, or `not-applicable`. No status is assigned.
- `recorded` would need `nonAxiomatizationRationale`. A normative production is not closed by a boilerplate rationale. This stop does not close productions.
- Pin the edition in `references/` before adding a leaf. The gate re-extracts each HTML, XHTML, XML, and text file there.
