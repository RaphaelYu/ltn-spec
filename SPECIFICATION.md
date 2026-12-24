# LTN language specification · Draft 31

LTN is a controlled English language for writing a specification and deriving a source-linked logical model. A document can declare what is possible, state what is required and supply evidence about particular cases. A reader must be able to tell those three uses apart.

This working draft describes the English surface language. The ordered [catalog](grammar.json) gives the recognition patterns. The examples illustrate individual interpretations. The language can evolve as readers find ambiguous cases.

## 1. Read a complete example

In [Library requests](examples/library.ltn), a librarian handles two requests. Both reach the finished state. The first receives a confirmation. Does a completed request imply a fulfilled duty?

> When a request ends in acceptance, its librarian must send a confirmation for that request within five seconds.

The [rule at line 14](examples/library.ltn#L14) binds each accepting request to its own librarian through the role declared on line 7. For First, the trigger is line 41, the actor link is line 31 and the send is line 43. The corresponding instance retains these four supporting lines, including the rule. The send at second 5 meets the inclusive deadline.

| Request | State after the two finish events | Deadline | Evidence through second 6 | Duty |
| --- | --- | --- | --- | --- |
| First | finished | 5 | Desk confirmed First at 5 | satisfied |
| Second | finished | 6 | No matching send yet | open |

The histories answer separate questions. Change the last instant to 7. Only Second becomes overdue. Restore 6 and remove line 16. The timeout policy changes from delegated to missing while both duties keep their original statuses. Neither change revises a recorded state transition.

## 2. Read a line

Input is UTF-8 text. Split on LF or CRLF, count lines from one and trim the ends of each line. Preserve interior spaces, case and punctuation. A nonblank line must match one whole production. A blank line ends a paragraph. An empty document is a diagnostic.

```text
document  = line { newline line }
line      = blank | chapter | section | note | statement
chapter   = "# " text
section   = "## " text
note      = "Note: " text
statement = one accepted sentence or requirement annotation from the ordered catalog
```

Here braces denote repetition and the vertical bar denotes alternatives. Each heading requires nonempty text. A section needs an enclosing chapter. Headings delimit paragraphs and a new chapter clears the section. Notes retain provenance and add no rule. A fragment may omit headings.

### Recognition and precedence

Each G identifier denotes a position in the Draft 31 catalog. Try the ECMAScript patterns in order, taking the first match. Backreferences require the repeated words or names to agree. Each catalog entry has a chapter, exact pattern, example and the parsed kind of that example. The kind can depend on captures. G31 yields a role for exactly one and a multiplicity for at most one. G44 distinguishes records from observations.

For example, G51 and G57 both recognize the short request confirmation with an explicit target and **must**. G51 wins and emits a response with a local target binding. Under a declared request concept the norms analysis also uses this binding. Adding a deadline selects G57. Removing the explicit target and using **may** matches neither the short G66 production nor G57. Diagnose the unsupported sentence. Never silently replace may with must.

| Chapter | Catalog entries | Logical contribution |
| --- | --- | --- |
| 1 · References | G47–51, G62 | Chapter, section, note, local variables, trigger, actor and message target |
| 2 · Structures | G28–33, G38–46 | Concepts, subtypes, keys, facts, directed links, pair inference and evidence requirements |
| 3 · Behavior | G22–27 | Initial state, typed events, transition decisions and occurrences |
| 4 · Norms and time | G57–61, G68 | Trigger, modality, deadline, exception, observed send and clock |
| 5 · Review | G63–67 | Outcome domains, coverage demands, responses and delegation |
| 6 · Correlation | G17–21 | Directed answers and guarded comparison of two fields |
| 7 · Scoped replies | G52–54 | Earlier receipt by the same actor in the same context |
| 8 · Consolidation | G55–56 and the choice in G54 | Permission, processing order and explicit joint discharge |
| 9 · Scalar constraints | G34–37 and units in G38 | Exact bounds, intervals and allocation categories |
| 10 · Membership | G15–16 | An offer, its selected subset and the corresponding answer link |
| 11 · Composition | G10–14, G69–70 | Ordered parts, joins, whole-value validation and failure duties |
| 12 · Procedures | G01–09 | Entry, inherited force, ordered steps, interruptions and handlers |
| 13 · Interchange | Projection of Chapter 6 | Additional scope supplied by the author, no new source production |
| 14 · Conditions | G71–72 | Named Boolean expressions, dependencies, exceptions and alternative responses |
| 15 · Predicates | G73–75 | Integer comparisons between fields, literal thresholds and inclusive ranges |
| 16 · Expressions | G76 | Typed arithmetic, named intermediate values and source-linked calculations |
| 17 · Collections | G77–80 | Member quantification, counts, sums and extrema over typed relationships |
| 18 · Navigation | G81–82 | Singular ownership and comparisons across directed relationships |
| 19 · History | G83–84 | Effective intervals and historical field comparisons |
| 20 · Transfers | G85–86 | Mark changing roles and record their effective intervals |
| 21 · Windows | G87 | Count distinct targets during a period before a recorded time |
| 22 · Duration | G88 | Accumulate separate stays with the same target |
| 23 · Continuity | G89 | Compare uninterrupted stays against a duration threshold |
| 24 · Tolerance | G90 | Allow a bounded interruption between visits to the same target |
| 25 · Evidence requirements | G91–G92 | Declare a retention bound and a loss guarantee |
| 26 · Verification scope | G93–G96 | Name the decision, omitted rules and changed observations |
| 27 · Named verifications | G97 | Verify independent requirements in one document |
| 28 · Protected repairs | G98 | Preserve selected fields when comparing revisions |

### Vocabulary and values

Use lowercase ASCII words for concepts and roles. Individual productions determine the number of words and any literal plural suffix. Symbolic labels start with an uppercase ASCII letter followed by letters or digits. Local request names in G50 are single uppercase letters. Quoted identifiers are case sensitive. Exact token restrictions appear in the catalog.

| Type | Known example | Representation |
| --- | --- | --- |
| Boolean | `false` | JSON Boolean |
| Integer | `9007199254740993` | Exact decimal string within signed 64-bit range |
| String | `"Hello"` | Text between quotes, no embedded double quote |
| Byte sequence | `hex"00AF"` | Lowercase hex pairs retaining leading zeros and length |
| Enumeration | `queued` | Lowercase member, or an extension of an open list |

The literal `unknown` gives an unknown fact with a null value. The quoted string `"unknown"` is known text. Absence of a fact is different from supplying an unknown fact. Check the field declaration before interpreting the G42 literal. Respect nonnegative restrictions and literal units. Bounds are inclusive. Clock values, durations and their sums must fit nonnegative safe integers.

## 3. Bind the document

1. Preserve the line and enclosing chapter heading line of each node. Keep paragraph membership and section heading lines separately. Missing enclosing headings use null. Source coordinates are local to a revision.
2. Collect declarations across chapters. Resolve the single-parent hierarchy and reject cycles or unresolved parents. Resolve inherited keys, fields and role declarations. A role declaration in a reference fragment can stand alone. A typed relationship needs compatible concepts and records.
3. Keep record identity separate from observation labels. A partial observation can resolve to an existing record without inheriting its facts. Check the evidence supplied for that label. Distinct outgoing targets count toward multiplicity. Missing evidence on a partial observation cannot establish the absence of every possible link.
4. Introduce local variables per rule. Resolve each reference to one candidate. In G49 the two candidate requests make both references ambiguous. G50 permits independently named owner and target. Binding errors must remain visible.
5. Derive only licensed relations. For example, shared membership can establish a peer pair. A peer pair alone cannot identify its group. Preserve supporting declarations and links. Keep symbolic evidence ordered wherever the construct depends on order.

## 4. Interpret requirements and evidence

**State.** A typed event applies to one record. An accepted transition updates that target alone. A self-loop accepts. A terminal state rejects. An unspecified decision leaves the next state unresolved. Stop a state history at its first rejected or unspecified event and retain the last justified snapshot.

**Time.** Process symbolic observations in nondecreasing time and then source order. Evaluate an exception at the trigger. A matching response must agree on actor, message, subject and any required context. A send at the deadline counts. A late send cannot repair an expired duty.

| Force | When applicable | Matching send | Window passes without send |
| --- | --- | --- | --- |
| must | open | satisfied | overdue |
| must not | forbidden | violated | respected |
| should | recommended | followed | departed |
| should not | discouraged | departed | followed |
| may | permitted | exercised | expired |

An exemption applies to one rule. An open duty has an identified obligation awaiting further evidence. Unknown applicability leaves the obligation itself unsettled. A permission does not require a send. Scoped consolidation needs an explicit choice and the latest eligible processed target.

G57 accepts both recommendation directions with an explicit target. G68 records an author justification for exactly one established departure. The status remains `departed`.

**Related objects.** A confirmed answer activates the corresponding comparison. An unrelated pair is inapplicable. Missing link evidence remains unknown even with equal values. Compare bytes exactly. For a selected member, search only the linked offer. Absence from a complete offer can refute membership. Absence from a partial offer can leave the question open.

**Composition and procedures.** Compare ordered occurrence identities separately from joined data. A matching prefix leaves completion open. Validate UTF-8 after joining complete delivery bytes. A procedure binds an invocation, actor and target. Track its inherited force and steps. An exit may require an abort. A separate abort observation discharges that requirement.

**Validation and consequences.** G69 consumes a declared UTF-8 check on a combined field. G70 supplies explicit evidence of a failure action.

**Conditions.** G71 names a Boolean expression. G72 selects a required response with an optional exception and alternative.

**Numeric predicates.** G73–75 define Boolean names from exact integer comparisons. Both fields belong to the same subject. Check units and literal domains before interpreting evidence. Missing operands give unknown.

**Derived fields.** G76 supplies read-only signed integers to further calculations and comparisons.

**Collections.** G77–80 derive numeric and Boolean results from outgoing relationships.

**Navigation.** G81 declares an exactly-one role. G82 compares a local integer with a field reached through one or more such roles. Keep the attempted steps, terminal field and reason.

**History.** G83 assigns a dated integer value to a record. G84 selects a value using the subject’s time field. Record the timestamp, matching intervals and reason.

**Changing relationships.** G85 marks an exactly-one role. G86 records historical membership. A G84 query evaluates marked steps at the same time as the terminal field. Each dated step reports its matching intervals.

**Temporal quantification.** G87 defines a named condition over the distinct targets of a changing role. The condition result includes a `window` trace with bounds, contributing intervals, distinct labels, gaps and an exact count when available.

**Accumulated duration.** G88 groups clipped intervals by target and compares their total time. The `window` trace includes observed totals, qualifying targets and bounds on the largest total.

**Continuous duration.** G89 merges adjacent intervals for one target. The `window` trace records confirmed runs, their evidence and bounds on the longest stay.

**Interruption tolerance.** G90 adds a per-break allowance to a continuity condition. The trace reports elapsed spans, break lengths, possible uncertainty and supporting records.

**Evidence and review.** G91 bounds the observations retained. G92 specifies how many losses the conclusions must survive. G93–G96 identify the decision, temporarily omitted rules and observations for comparison. An explicitly unknown input differs from an omitted input. G97 gives a verification its own name. Each named verification supplies its own scope. G98 protects a revised guarantee or allows a proposed repair to change it. Only an author can adopt the change.

## 5. Compare readings

In [Review assignments, line 7](examples/reviewers.ltn#L7), the minimum is two. For a minimum count, each distinct linked record contributes once. A complete list of one reviewer falls short of two. A partial list showing one reviewer leaves the result open. Three reviewers meet a minimum of two and exceed an exact count of two.

When reporting an ambiguous reading, include the sentence, the declarations it needs, the evidence and the two results. Keep the smallest change that distinguishes them. A sentence can match a pattern and still have an unresolved reference.

The catalog also lists the requirement annotation separately from G01–G98. It names a requirement and can identify predecessors. Keep the names distinct from record labels.

## 6. Sources

### Language conventions

The [Draft 31 catalog](grammar.json) gives the ordered recognition patterns. These references explain the notation and data formats used in this draft.

| Where used | Source and scope |
| --- | --- |
| Text and names | [RFC 3629 §3](https://www.rfc-editor.org/rfc/rfc3629.html#section-3) defines UTF-8. See the ASCII character table in [RFC 20](https://www.rfc-editor.org/rfc/rfc20.html) for the character repertoire. Draft 31 sets its own spelling and case restrictions. |
| Recognition | [ECMA-262, 16th edition, §22.2](https://262.ecma-international.org/16.0/#sec-regexp-regular-expression-objects) defines ECMAScript regular expressions. Draft 31 supplies the order in which to try them. |
| Values and time | [RFC 8259 §3](https://www.rfc-editor.org/rfc/rfc8259.html#section-3) describes JSON values. [ECMA-262 §21.1.2.5](https://262.ecma-international.org/16.0/#sec-number.issafeinteger) defines the safe-integer test. The choice to preserve signed 64-bit field values as decimal strings belongs to this draft. |
| Requirement words | Compare [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html) and [RFC 8174 §2](https://www.rfc-editor.org/rfc/rfc8174.html#section-2) on IETF keywords and capitalization. The lowercase words in an LTN sentence have the consequences defined in §4 of this draft. |

### WebSocket examples in the catalog

Some examples adapt selected conditions from I. Fette and A. Melnikov, [*The WebSocket Protocol*, RFC 6455](https://www.rfc-editor.org/rfc/rfc6455.html), December 2011. The table identifies the source of each idea. The example sentences simplify the protocol to illustrate language features. The cited passages govern the protocol itself.

| Catalog examples | What to look for in RFC 6455 |
| --- | --- |
| G01–G07 | [§2](https://www.rfc-editor.org/rfc/rfc6455.html#section-2) on the force of procedure steps, [§6.1](https://www.rfc-editor.org/rfc/rfc6455.html#section-6.1) on sending and interruption, and [§6.2](https://www.rfc-editor.org/rfc/rfc6455.html#section-6.2) on receiving. The short step names are illustrative. |
| G10–G13, G69 | [§5.4](https://www.rfc-editor.org/rfc/rfc6455.html#section-5.4) on fragment order and assembly, [§5.6](https://www.rfc-editor.org/rfc/rfc6455.html#section-5.6) on complete text messages, and [§8.1](https://www.rfc-editor.org/rfc/rfc6455.html#section-8.1) on invalid UTF-8. |
| G15–G16 | [§9](https://www.rfc-editor.org/rfc/rfc6455.html#section-9) on which extensions a server can select from an offer. |
| G17, G52, G55 | [§5.5.2](https://www.rfc-editor.org/rfc/rfc6455.html#section-5.5.2) on the Ping response, prior Close and timing advice. [§5.5.3](https://www.rfc-editor.org/rfc/rfc6455.html#section-5.5.3) on matching application data and outstanding Pings. G52 illustrates the response and exception only. |
| G34, G35, G37–G38 | [§4.1](https://www.rfc-editor.org/rfc/rfc6455.html#section-4.1) on version 13, [§5.5](https://www.rfc-editor.org/rfc/rfc6455.html#section-5.5) on the control frame payload limit, and [§7.4.2](https://www.rfc-editor.org/rfc/rfc6455.html#section-7.4.2) on the private-use status code range. |

The records, labels and event times in the examples are fictional. The five-second deadline in the library rule is an invented policy. RFC 6455 §5.5.2 gives qualitative timing advice and sets no five-second deadline.

## 7. Related Work & Research Foundations

This section is informative. A **direct reference** identifies a source used in a convention or example in §6. A **research case** shows how we tested the limits of an interpretation. A **comparison** describes another approach to a similar problem. None of these studies changes the rules of Draft 31.

### Controlled Natural Languages

**Comparison.** How much freedom can a sentence leave its reader? Tobias Kuhn’s [A Survey and Classification of Controlled Natural Languages](https://aclanthology.org/J14-1005/) (2014) treats naturalness and precision as separate dimensions. Consider the reviewer example in this draft. Both “at least two” and “exactly two” sound natural. A third reviewer makes the difference between the two readings observable.

### Formal Requirements and Verification

**Comparison.** Dimitra Giannakopoulou and colleagues describe how FRET explains a structured requirement, translates it into logic and supports simulation in [Formal Requirements Elicitation with FRET](https://ntrs.nasa.gov/citations/20200001989) (2020). In §1 of this draft, a reader can check a deadline by tracing one request from acceptance to confirmation. The words “for that request” explain why a confirmation for First leaves the duty for Second open.

**Research case.** We examined one condition in [3GPP TS 24.501 V18.11.1, §5.5.1.2.4, p. 343](https://www.etsi.org/deliver/etsi_ts/124500_124599/124501/18.11.01_60/ts_124501v181101p.pdf#page=344). During initial registration, a device that receives a REGISTRATION ACCEPT containing a 5G-GUTI must acknowledge that identifier with REGISTRATION COMPLETE. If the identifier is absent, this particular trigger falls away. Other conditions may still require the same response.

### Protocol Interpretation and Ambiguity

**Direct reference.** The response and exception in G52 come from [RFC 6455 §5.5.2](https://www.rfc-editor.org/rfc/rfc6455.html#section-5.5.2). A reader checking whether a Pong is required needs to know whether the endpoint had already received a Close. The passage gives timing advice. The five-second deadline in §1 belongs to the fictional library.

**Comparison.** Jane Yen and colleagues describe how a protocol author can clarify ambiguous passages before code generation in [Semi-Automated Protocol Disambiguation and Code Generation](https://raghavan.usc.edu/papers/sage-sigcomm21.pdf) (2021) and discuss the wider workflow in [Tools for Disambiguating RFCs](https://www.irtf.org/anrw/2021/anrw2021-final17.pdf) (2021). Maria Leonor Pacheco and colleagues study extraction of state machines from prose in [Automated Attack Synthesis by Extracting Finite State Machines from Protocol Specification Documents](https://arxiv.org/abs/2202.09470) (2022). Draft 31 starts with an explicit reading. The source link lets a reviewer check which conditions that reading preserves.

### Readability and Human Understanding

**Research case.** We examined Figure 4 and the following paragraph in §6.1 of Tobias Kuhn’s [The Understandability of OWL Statements in Controlled English](https://semantic-web-journal.net/sites/default/files/swj167.pdf#page=9) (manuscript, p. 9). The study compared Attempto Controlled English with an experimental Manchester-like language. Uncertain answers and timeouts earned half credit. The reported averages apply to those participants, tasks and scoring rules.

The study did not test LTN. A separate question for this draft is whether a new reader can explain why Second is still open at second 6 and what would change the answer at second 7.
