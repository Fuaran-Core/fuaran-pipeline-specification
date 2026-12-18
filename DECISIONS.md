# Decisions

Each entry is a decision this specification rests on, with what it chose, what it declined and why. A
later reader who disagrees should be able to find the argument here and answer it.

## 2026-11-16 — D1: the format is the bytes the first implementation already writes, written down

**Chosen.** The text states the canonical encoding a conformant implementation (Appendix B of the
text) has emitted for every pipeline it has saved: members sorted by UTF-16 code unit in every object,
absence by omission, `$type`-tagged steps, expressions and cells, the family's canonical float layout,
64-bit seeds as strings. The corpus is generated from that implementation's wire-surface harness.

**Declined.** A second design — declaration-ordered records, `null` for absence, sign-prefixed 64-bit
integers — on the model of the model-execution wire specification. It would read more like that
sibling format, and it would re-key every pipeline already hashed. The pipeline's bytes were already
an identity before this text existed; a specification that moved them would be the migration it
exists to prevent. The two formats are different, and §3.2 and Appendix A of the text say where.

## 2026-11-16 — D2: implementations find the corpus by path, under the directory name `Fuaran-Pipeline-Specification`

**Chosen.** A certifying implementation reads the corpus from a checkout of this repository under the
directory name `Fuaran-Pipeline-Specification`, beside its own checkout, or from the path the
environment variable `FUARAN_PIPELINE_SPEC` names (the repository root, which holds `wire-fixtures/`).
**The directory name is the interface**, not the repository name: an implementation hard-codes it,
and renaming it breaks every certifying build at once. It changes only by a recorded decision here,
with every implementation's lookup in the same change-set.

A certifying implementation **fails** when the corpus is absent, naming the paths it tried and the
clone command. It never skips: a gate that is green over nothing reads exactly like a gate that is
green over everything.

## 2026-11-16 — D3: `compute-pipeline-sha256-v1` — a content address over the canonical bytes, its identifier naming the format major

**Chosen.** The pipeline hash is `sha256:` and the lowercase hex SHA-256 of the canonical document's
UTF-8 bytes (§7.1). A pipeline with no canonical bytes — a non-finite real, an ill-formed string, a
repeated member — is refused, never hashed through a substitute. The identifier names the format
major: a change that moves any existing document's bytes mints under `-v2`, and a `-v1` hash stays
valid and distinguishable, because the identifier travels beside it (§7.4). Re-minting an old pipeline
under a newer format is a recorded act.

**Declined.** (a) A domain-separated digest (a prefix hashed before the bytes): it would distinguish a
pipeline hash from any other SHA-256 of the same bytes, which the identifier travelling beside the
value already does, and it would differ from the digest the first implementation already keys its
saved incremental state by. (b) Minting under the model-execution specification's
`canonical-json-sha256-v1`: that rule lays out numbers, integers and escapes differently, so it would
be a second identity for the same pipeline (§7.3).

**The hash excludes node ids.** It is computed over the lowered list of steps, which has none, so a
pipeline reached by two edit histories has one hash. The tree form's own content address, which
covers the ids, is a different digest (§7.3) and is specified with the tree form.

## 2026-11-16 — D4: forward coupling — a new kind lands in the codec, the text, the schema, the corpus and the manifest in one change-set

**Chosen.** From this specification's first version on, a new step kind, expression kind or registry
token, and any change to a member, ordering, encoding, refusal class or digest, lands in one
change-set across: this text, `schemas/v1/`, the corpus and `manifest.json` (regenerated, never
hand-edited), the checks in `wire-fixtures/` where they encode a registry, and the codec of every
certifying implementation (§9.5). The first implementation's suite holds its committed copy of this
corpus to its own emission, so a kind it adds without regenerating the corpus fails its build.

**Why.** It is the rule the family's other wires adopted after each learned that a corpus lagging its
emitter certifies nothing. Writing it down before the first new kind arrives is what makes it a rule
rather than a lesson.

## 2026-11-16 — D5: public, Apache-2.0, Compute vocabulary only, enforced by a sweep

**Chosen.** This repository is public and Apache-2.0 from its first commit. Its normative text names
no implementation, product or application (the family's convention 14); the implementation the corpus
is generated from is named once, in the non-normative Appendix B. `run.ps1` sweeps every file the
repository would publish for names outside Compute's vocabulary and fails on a hit. Examples are
generic: an `amount`, a `region`, a `price`.

## 2026-11-16 — D6: what is Core's is cited, not restated

**Chosen.** Two parts of a pipeline document are another specification's: unit text (the Fuaran Core
unit package's grammar and canonical text) and an embedded source's columnar encoding (the tree wire
format specification's embedded `Transform` source sections). The text adopts both by citation,
normatively, and restates only what a pipeline adds. A restatement would be a second copy of a
grammar, and two copies of a grammar drift.

## 2026-11-16 — D7: the lenient spellings an implementation reads are not the format

**Chosen.** The first implementation reads a set of spellings no emitter writes (`avg` for `mean`, a
`col` for a sort key's `column`, and others, listed in Appendix B). They are recorded as
non-normative. A conforming reader need not read them, and the corpus carries no vector for them.
What a reader MUST tolerate is stated normatively (§3.4) and carried by `accept` vectors: member
order, whitespace, unknown members, string escapes, decimal and unit spellings, and the two spellings
of a default.

**Why.** Each lenient spelling admitted into the format is an obligation on every other reader,
forever, in exchange for a convenience to authors of one implementation's input.

## 2026-11-16 — D8: a date or an instant is read only in its canonical text

**Chosen.** A `Date` or `Timestamp` cell whose value is not its one canonical text is refused
(`invalid-value`), where a decimal's non-canonical text is read as the number it names. A decimal
text has one obvious value however it is written; `15/01/2026` has no defined reading, and two
spellings of one day would be two pipelines with two hashes. The first implementation tightened its
reader to this in the change that cut this specification.

## 2026-11-28 — D9: the tree form is specified as documents — a tree, an op, a script — with two digests, and the application of ops left to an implementation

**Chosen.** §11 adds the pipeline's tree form, which the first implementation already emits, under
D1: the text writes down its bytes. A tree is a `pipeline` node whose children are `step` nodes, each
carrying an id and its step in the pipeline document's own encoding; an op is one of six tagged
objects; a script is an array of ops. The `tree` family the manifest reserved (§9.4) is filled: trees
as `hash` vectors, ops and scripts as `round-trip` vectors, malformed nodes and ill-typed ops as
`reject` vectors, member order as `accept` vectors, each entry naming its document in a `document`
member. Two schemas join `schemas/v1/`. One refusal class is added, `ill-shaped` (§10), for a node that
is not a pipeline tree.

A tree has **two digests**. Its pipeline hash is the hash of the pipeline it lowers to, so it excludes
the ids and is the hash the list already had (D3). Its **content address** covers the ids, because it
is the tree's identity where an op, which addresses a node by id, changes it. It is written `sha256:`
and the digits, as every digest of the corpus is.

**A tree in which two nodes carry one id is refused** (§11.1, rule 4). An op addresses a node by its id,
so such a tree has no single reading. The first implementation's reader read one before this change and
was tightened in the change that made this text, as it was for dates (D8).

**Declined.** (a) *Certifying the application of ops* with vectors of a tree, an op and the tree that
results. What an op does to a pipeline tree is stated (§11.3), but whether an implementation applies it
alike is a claim about the implementation: the first one also refuses an edit after which a step reads
a column absent where it runs, which rests on a schema walk this document does not state (§1). Its law
corpus certifies that; this corpus certifies the documents. (b) *A minting identifier for the content
address*, on the model of `compute-pipeline-sha256-v1`. Nothing carries a tree's address beside an
identifier yet; the text says what it is and that it is not a pipeline hash, and an identifier is
additive when something needs one. (c) *Fixing how an edit mints an id.* Only the lift's rule is
fixed (§11.2), because two lifts of one pipeline must give one tree; an id an edit introduces is the
editor's, and the content address records whatever it chose.

## 2026-12-03 — D10: a weighted aggregate names its weight column in a late `weight` member, and whether the two agree is the evaluator's check

**Chosen.** The aggregate registry gains four tokens, `weightedSum`, `weightedMean`, `weightedVariance`
and `effectiveN`, each reading two columns: the values (`of`) and their weights. An agg names the second
in a late member, `weight` (§5.1, §8), written only when it names one, so every agg written before keeps
its bytes and its hash, and neither the format version nor the minting identifier moves. A reader reads
`weight` as written; that a weighted aggregate names a weight, and that no other does, is refused by an
evaluator when it plans the step, as is a weighted aggregate in a `pivot`, which carries no weight column.

The corpus's per-case documents carry `weight` only for the four. The first implementation's builder
fills every optional member, and left alone it would have written a weight beside `sum`: a document an
evaluator refuses, and a new byte in every unweighted aggregate's vector for a member that aggregate
does not carry.

**Declined.** *A reader rule on the model of `ntile`'s `n`* (§5.1, refused by the checker). The first
implementation's reader reads what was written and its evaluator refuses the disagreement, naming the
aggregate; a reader rule would make the same document unreadable instead, so an implementation could
not load a stored pipeline to say what is wrong with it.

## 2026-12-13 — D11: `dateTrunc` joins the scalar functions, and an instant's day is its UTC calendar day

**Chosen.** The scalar-function registry gains one token, `dateTrunc` (§5.3, and the schema's `apply`
enum). An `apply` of it carries two arguments, `(unit, expr)`, in that order, the order `datePart`
already reads. `unit` is one of five strings, `year`, `quarter`, `month`, `week` and `day`, compared
byte for byte. `expr` is a date, or an instant of any resolution (`timestamp`, `timestamp_ms`,
`timestamp_us`, `timestamp_ns`), read as its UTC calendar day. The result is always a date, the first
day of the unit containing that day: 1 January; 1 January, 1 April, 1 July or 1 October; the first of
the month; the Monday on or before the day (the ISO 8601 week start, so a Sunday truncates six days
back); the day itself. A null `expr` gives null whatever `unit` is. A `unit` outside the five, a
null or non-string `unit` beside a non-null `expr`, and an `expr` that is neither a date nor an instant
are evaluation errors, not refusals of the document, exactly as `datePart`'s part is.

`cast(<instant>, date)` is the UTC calendar day containing the instant, for all four instant types: the
count of units since `1970-01-01T00:00:00Z` divided by a day's units, rounded toward negative
infinity, so `1969-12-31T23:59:59Z` is `1969-12-31`. No zone or offset is applied; a null gives null.
`dateTrunc` reads an instant through this same rule, so the two cannot disagree about a day.

Both are stated in §5.2 as **calendar meanings**, the one exception to §1's rule that the document does
not state evaluation semantics: a date-valued result read on an unnamed clock has no single reading,
and an instant is already a UTC instant (§4.1 writes it with `Z`). Every kind
stays pinned (§6): the arithmetic is integer. The change is additive (§8): a new registry token, no
moved bytes, no new member, so neither the format version nor the minting identifier moves.

**The corpus is not changed here.** It is generated by the certifying implementation, whose suite
holds the committed corpus to its own emission byte for byte (D4); a hand-added vector would fail that
build. So the `dateTrunc` token vector lands by regeneration with the implementation change that
evaluates it (Phase 866; §9.5 item 3), and until then §9.2's `token` family lacks that one vector.
`cast` to `date` already has its vector (`token/cast-type-date`); the UTC rule changes no byte, so it is
text and this decision only. There is no reject vector, because an unknown unit is an evaluation error.
The checks in `wire-fixtures/` need no change: `validate.mjs` reads the registry from the schema's
enum, and `emit.mjs` restates no registry.

**Declined.** (a) *A reader rule refusing an unknown `unit`.* `unit` is an expression, which may be a
parameter or a column, so a reader cannot know it in general; and a rule for literals only would
differ from `datePart`, whose part has never been the reader's. (b) *`hour`, `minute` and `second`
units returning an instant.* The result would then be a date for some units and an instant for others;
one result type is the simpler contract, and a finer grain is additive when something needs it.
(c) *A local-time or zoned reading of an instant.* The format carries no zone anywhere, and a day that
depends on the evaluator's clock is two pipelines with one hash. (d) *A Sunday week start, or a
week-of-year unit.* ISO 8601's Monday is the standard's own week start, and a
week number is `datePart`'s kind of question, not a truncation. (e) *A bound on the result.* The rule is
stated over the proleptic calendar without one; the single case that leaves §4.1's range, `week` of
`0000-01-01` or `0000-01-02` (a Saturday and a Sunday), falls in `-0001`, and whether an evaluator
holds such a date is its own range, as for every date arithmetic.

## 2026-12-14 — D12: a 64-bit integer cell, `Int64`, written as the seed is, and the column type `int64`

**Chosen.** The cell-kind registry gains `Int64` (§4.1, §5.3), and the column types gain the tag `int64`
(§4.4), a `cast` target and an embedded source's field type. An `Int64` cell's value is a JSON string of
its decimal digits under §3.1 rule 7, the seed's spelling for the seed's reason: an optional `-`, no
leading zero, no `+`, zero as `0`, within the signed 64-bit range. It is the column model's own spelling
of the value, so a literal and a column cell of one value are one text.

A reader reads only that text, as it reads a date (D8) and not as it reads a decimal: a string that is
not the text or lies outside the range is `invalid-value`, and a JSON number in the string's place is
`wrong-type`, whatever its value. One value has one spelling, and a number a reader parses as a double
has already lost the digits past `2⁵³`. `Int` is unchanged, a 32-bit integer token, and `Int 1` and
`Int64 "1"` are two cells.

**The version.** Additive (§8): a new cell kind and a new column type tag, no moved bytes, no new member
on any existing kind. Format version 1 and `compute-pipeline-sha256-v1` stand, and every existing vector
keeps its bytes and its digest.

**The corpus.** Twelve vectors join it, listed in the manifest: the harness's `Int64` cell and the `cast`
to `int64`, which the certifying implementation emits once its column model carries the type; the two
extremes and a value past `2⁵³`; a filter comparing a column cast to `int64` with a literal past
`2⁵³`; and six reject vectors — a JSON number, a leading zero, `-0`, a `+`, a fraction, and a value one
past the range. They are committed with the text, in the same change-set as the implementation whose
emission reproduces them byte for byte (D4). No `accept` vector is added: no non-canonical spelling is
read. The schema's `seed` pattern is renamed `int64` and serves both members, and `validate.mjs`'s range
rule likewise; there is one 64-bit integer text, not two.

**Declined.** (a) *Widening `Int` to 64 bits.* It would change an existing member's meaning (§8), move
the version, and make every reader holding `Int` in a 32-bit integer wrong. (b) *A JSON number for
values a double holds exactly, a string otherwise.* Two spellings of one type, chosen by magnitude: a
reader would need both, and an emitter would need the rule, for no gain over the string. (c) *Reading
non-canonical text* (`"007"`, `"+7"`) as a decimal's is read. Unlike `012.50`, a 64-bit integer has no
legacy spelling to tolerate, and the type is new, so the strict reading costs nothing now. A reading
added later is additive; a reading taken away later is not.

The embedded columnar encoding §4.5 cites does not yet state an `int64` column. The text names the
column package as that column's authority until it does; the corpus carries no embedded `int64` vector.

## 2026-12-18 — D13: two downsampling steps, `lttb` and `envelopeBin`, keep whole input rows in input order, and which rows they keep is stated here

**Chosen.** The step-kind registry gains `lttb` and `envelopeBin` (§5.1, §5.3, the schema's step union),
each with a 32-bit integer count slot (`threshold`, `buckets`; §4.2), an ordering column `x`, a value
column `y` and an optional `withheld` naming a `bool` column. Both answer their input's schema and a
subset of its rows, whole and in input order; neither computes a cell. `withheld` is optional and
omitted when it names nothing (§3.1 rule 4).

**The meanings are stated (§5.1), as a second exception to §1.** For every other step, what its members
mean fixes what it answers up to the evaluator's arithmetic. For these two, the rows kept are the
whole answer and the count alone does not say which rows those are, so the rule is written down:
points, gaps and withheld rows; that gaps and withheld rows split the series and are kept (the first of
each run of gaps, every withheld row); that the ordering must not decrease; `lttb`'s share of the
threshold per run, its bucket bounds in integers and its area; `envelopeBin`'s equal spans of the
ordering; the earliest-row tie rule for both; and the refusals in the order an evaluator meets them.
Both steps stay pinned (§6): the geometry is double arithmetic in a fixed order with no transcendental
function, so every conformant evaluator keeps the same rows.

**Refusals are evaluation errors, with no reject vector.** A count below its least (`threshold` below 3,
`buckets` below 1), an absent or ill-typed column, a decreasing ordering and a non-finite point are
refused by an evaluator, not by a reader, exactly as `dateTrunc`'s unit is (D11). The count is a slot,
and a parameter's value is not in the document, so a reader cannot know it in general; no slot in this
format carries a value bound (`limit.n`, `kmeans.k` and `bootstrap.replicates` admit any 32-bit
integer), and the certifying implementation's own `step` vector for each kind carries a count of 1,
which its reader reads.

**The version.** Additive (§8): two new step kinds, no moved bytes, no new member on an existing kind.
Format version 1 and `compute-pipeline-sha256-v1` stand, and every existing vector keeps its bytes and
its digest. The implementation change that evaluates the steps (Phase 852) lands in the certifying
implementation's 0.55.0.

**The corpus.** Three vectors join it, by regeneration from the certifying implementation in the same
change-set (§9.5, D4): `step/lttb` and `step/envelope-bin`, the harness's document for each kind with
every optional member present, and `pipeline/downsample`, an `lttb` with a parameter threshold and a
`withheld` column followed by an `envelopeBin` with a literal count. The checks in `wire-fixtures/` need
no change: `validate.mjs` reads the step kinds from the schema and the steps add no rule a schema cannot
state, and `emit.mjs` restates no registry.

**Declined.** (a) *Members only, the selection left to the evaluator as §1 leaves other semantics.* Two
evaluators could then keep different rows for one document, both conformant, and a hash would name two
answers. (b) *A reader refusal of a literal count below its least.* It would differ for a literal and a
parameter of one value, and no other slot is read that way. (c) *A withheld flag carried by the cells.*
The cell model has none, and a step that wrote one would compute a cell; a named `bool` column needs
nothing the format lacks. (d) *Dropping gap rows, or reading a null as zero.* The first hides where a
series breaks, the second invents a value. (e) *Sorting by `x` first.* It hides an upstream defect and
would choose the order of ties for the caller. (f) *`envelopeBin` over equal counts of rows.* A chart's
columns are equal spans of the ordering, and equal counts distort an irregularly sampled series; it is
additive as another step if something needs it.
