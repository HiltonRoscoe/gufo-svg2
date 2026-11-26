# gUFO-SVG 2

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/svg2#`. Turtle prefix `svg2`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.

## Edition

Scalable Vector Graphics (SVG) 2, W3C Candidate Recommendation Snapshot, 6 October 2026. The catalog pin is `https://www.w3.org/TR/2026/CR-SVG2-20261006/`. The pinned copy is `references/CR-SVG2-20261006.html`. No corrigendum of that snapshot is in force.

This repository records that date and stops. It does not axiomatize the Candidate Recommendation. SVG 1.1 Second Edition, 16 August 2011, is a Recommendation in the member list and is not tracks. It is not encoded. SVG Tiny 1.2 and SVG 1.0 are members and are not tracks. The board pin is unchanged.

The spine imports `http://purl.org/nemo/gufo#` and `https://hiltonroscoe.com/ns/gufo/markup#` only. No domain class is declared. The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `svg2:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/                    pinned edition (PDF files are gitignored)
ontology/foundational.ttl      Phase 1 spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl Phase 1 examples. Empty until the first class
ontology/clauses.ttl           leaf manifest. No leaves while the pin is a Candidate Recommendation
ontology/coverage.ttl          one Coverage- entry per leaf, none yet
ontology/extracted-manifest.txt  re-extraction of the pinned Candidate Recommendation
ontology/provisions.tsv        requirement rows from that extraction
cq/                            competency-question catalogs the gate executes
docs/clause-map.md             clause to phase map, written before any class
tests are under src/test/java
skills/ontology-inconsistency-triage/
ci/gate.ps1
```

Write the clause map before adding a class. Generation declares no domain class. Do not fill the empty spine with a `gufo:Kind` of `gufo:Object`. For each construct that also exists in another ontology, record import, subclass, alignment, citation, or a shared third ontology in the module comment before the axiom. Modules of this specification import one another. Do not add classes to another specification's namespace.

Each later phase is one module, one A-box, one catalog, and one gate test. A normative production is encoded, or recorded with a rationale that names an expressivity limit.
