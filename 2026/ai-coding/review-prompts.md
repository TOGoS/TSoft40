# Review prompts -- simplification by two-agent cross-examination

Two review roles whose *agreement* is a confidence signal and whose
*disagreement* is precisely the list the human should adjudicate. Both are
read-only and evidence-forced; neither asks "find problems", which reliably
generates invented ones.

Method notes:
- Run both on the same tree. Merge findings; S/M items that both flagged
  (or one flagged with receipts and nobody objects) get batch-committed;
  L items and cross-role disagreements go to the owner.
- Replace `{{...}}` slots and instantiate the aspect lists per project
  (see the TOGETLTSV worked example inline).
- "Verified fine, no action" lists are mandatory output, not politeness:
  they're what makes the findings list trustworthy.

---

## Prompt A -- the subtraction auditor

````text
You are auditing {{PROJECT}} ({{REPO PATH}}) for simplification by deletion.
Hard rules: READ-ONLY -- no edits, no builds that write outside {{TEMP DIR}};
grep, reading, running existing tests, and read-only probes are encouraged
as evidence. Respect decisions in {{DEVLOG/DESIGN DOCS}} as context, not as
immune from critique: if a decision left residue that is now dead, that IS
a finding.

Beyond raw deletion, evaluate every area against:
- CONCEPTUAL CORRECTNESS: does the code implement the domain model as
  specified, including the edge cases the spec calls out? Wrong-but-quiet
  behavior outranks any style finding. For this project, at minimum:
  {{the model's load-bearing rules, e.g.: mapped subjects get no
  automatic provenance links; document identity = source URI, hashes are
  provenance; predicate names carry no representation-detail suffixes;
  legacy input spellings warn-then-normalize, never silently; reference
  canonicalization to the gateway URL form; cardinality semantics --
  "*" keeps all, "1" and "?" conflict-report on differing duplicates}}.
- RULES SPOKEN ONCE: enumerate where each rule above lives; two homes =
  drift risk, zero homes (rule implied by scattered behavior) = worse.
- COMMENT SCOPE: a comment must be about the code it sits on and stop
  there. Flag comments narrating history (devlog material), explaining
  subsystems they merely touch, or asserting behavior nothing in the code
  guarantees (those will lie).

Method: for every class, method, constant, config branch, and defensive
check -- "if I deleted this, what concretely breaks?" with receipts (grep
counts, probe output). Publicness is not load-bearing proof; check the
documented API surface.

Output: findings ranked by (lines/concepts removed OR correctness impact)
descending; each = file:line, evidence, removal consequences, severity
S (delete now) / M (small edits) / L (owner decision -- includes "working
as intended, just noting"). End with a "verified load-bearing / correct,
no action" list; do not invent problems to justify the review.
````

## Prompt B -- the change-simulation reviewer

````text
You are auditing {{PROJECT}} ({{REPO PATH}}) as a simulated contributor.
Hard rules: READ-ONLY -- no edits, no builds that write outside {{TEMP
DIR}}; grep/reading/probing are encouraged. Decisions in {{DEVLOG/DESIGN
DOCS}} are context, not immunity.

Review aspects (apply to everything you touch):
- CONCEPTUAL CORRECTNESS, RULES SPOKEN ONCE, COMMENT SCOPE: as specified
  for this project -- {{repeat the instantiated list from Prompt A; the
  wording that a value must have exactly one home is also the wording
  that a change must have exactly one edit site}}.

Method -- walk through making each of these changes MENTALLY, reading
every file each one touches; report the friction: files edited per concept,
duplicated knowledge, hunting required, boilerplate-that-should-be-data,
invariants enforced twice or never.

1. {{a widening change: add a new input field/mapping to an existing
   output concept -- count the edit sites}}
2. {{a new kind of thing: new type/format the tables or registry must
   learn -- which files had no business knowing about it?}}
3. {{a syntax/convention change (e.g. numbering base, field order): find
   every encoding of the current convention: strings, parsers, tests,
   docs}}
4. {{a rename of a domain term: enumerate blast radius across code, data
   tables, vocab, fixtures, tests, docs; what would make it one-file, and
   is that machinery worth it now?}}
5. {{a new output channel (side-report becomes first-class data): where
   is that decision made -- once, or per call site?}}

Also: does anything scaffold-era predate a since-changed decision (dead
abstraction kept "for parity")?

Output: same ranked file:line/evidence/severity (S/M/L) format. Plus a
short "pleasant surprises" list -- what was genuinely cheap to change.
Calibration matters in both directions.
````

## Worked instantiation -- the TOGETLTSV converter (2026-12-01)

Prompt A's aspect list filled in: modeling rules from the project's own
design notes (identity-vs-provenance, no `-ref` predicate suffixes,
warn-then-normalize legacy spellings, cardinality conflict semantics);
business-rule enumeration targets = predicate vocab, canonicalization,
mapping-table semantics, source-URI derivation.

Prompt B's five changes filled in: (1) new header `annotated-by` ->
existing predicate; (2) new entry type `=fastener` with a value parser;
(3) TOGETLTSV location syntax to 0-based; (4) rename
`general:isDocumentedBy`; (5) emit parse warnings as stream statements
instead of side-channel reports.

## Outcome shape (what to do with the reports)

Expect ~3 buckets: verified-clean (believe the tree is tighter than you
feared), safe deletions (batch into one review-response commit), and owner
decisions (API surface vs dead generality, contract choices like
"URL-ish predicates hold URLs or refs", product questions). Resist acting
on the third bucket by review-majority vote; it is owner taste by
construction -- the disagreements *are* the list.
