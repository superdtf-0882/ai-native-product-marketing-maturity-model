# Changelog

## v1.2.0 — 2026-12-29

**D1–D3 re-rendered from the shared intelligence layer at v1.5, in SDLC `v1.6.1`, and five additions to "How to read this model".** The words were approved by David Facer on 12/29/2026 ("Yes, I approve everything on this page"), and drafted by DT2. No level, transition, verification or sustainment that this model writes itself changed.

**What the layer changed since v1.3,** which this model rendered until now: at D2, Level D and the step and test into it say how Engineering, and the agents working with it, reach the personas; at D3, the test for Level C asks for a thesis revised after it was first issued, where it said after launch. The SDLC model's changelog says more.

**What the notes now say:** when a level is reached; that a function means its people and its agents; who may give an approval at Level E of D5 and D7, which name no person; that the family's guardrail rule and no-guessing rule apply here; and that D1–D3 are read with the layer's own notes.

**Every way a score can move:**

| Dimension | A score taken against v1.1.0 may move |
|---|---|
| D2 | A D may read C where a requirement doesn't name the personas it serves, or where agents that work with Engineering don't read them there before they act, as their normal practice. |
| D3 | A B may read C where the thesis was revised after it was first issued and before any launch. |
| Any dimension | A level scored from its description or its verification alone may move, if the other didn't hold. A level lost only because the practice had gone past what it describes may be regained. |
| Any dimension that names a function | Either way. Up, where a verification couldn't be applied to one person with several agents. Down, where a function's people have what the level asks and its agents don't. |
| D5 and D7 | An E may read D where an agent approves its own proposals, or approves with no delegation by name and limits. A D may read E where it was held there only because an agent, and not a person, approves another's proposals within such a delegation. |
| D8 | An E still needs D11 at D, so a D11 that moves below D takes D8's E with it. |

A change at one level can move a score at any level above it, so D2's change at Level D can also move an E.

Changed: the version line; five of the reading notes; D1–D3's three basis lines and four rendered lines; the README's link and tag; the short form's note of where D1–D3's cells come from. Every line keeps its number. Work Item OKF-TOGAF#306.

## v1.1.0 — 2026-11-18

**D1–D3 re-rendered from the shared intelligence layer at v1.3, in SDLC `v1.5.0`.** This model renders D1–D3 from STD-SHARED-INTELLIGENCE, which moved from v1.2 to v1.3, ratified by David Facer on 2026-10-18 and released in SDLC `v1.5.0`. D1–D3 now measure how current the intelligence is when a question arrives, not how often it is updated. Eighteen rendered lines change, each the layer's own line at v1.5.0; the D1–D3 block keeps its length, so no line number in the matrix moves. SDLC's `v1.5.0` changelog says what changed in the layer.

**How a score can move:** D1–D3 against this tag are scored with SPEC-D6-SCORE v1.6, by this model's instrument at v1.1; against v1.0.3 and earlier they stay v1.5's, and the two are not comparable, in the three ways SDLC's `v1.5.0` changelog names. D4–D11 are unchanged.

Changed: the version line, the reading note and D1–D3's three basis lines; the eighteen rendered lines; the README's link and tag; the short form's note of where D1–D3's cells come from. Work Item OKF-TOGAF#213.

## v1.0.3 — 2026-10-17

**Layout only: text-neutral under STD-MODEL-PARTS v1.1.** The matrix takes the family's common form in full (§5.2): the reading rules take the common title, *How to read this model*; the two open questions move from the reading rules' bullets into a `### Flags` section under it, each beginning with its dimensions, word for word as v1.0.2 worded them; and the four vantage paragraphs at E are marked `**Vantage:**`. The README and the short form's comment point to the Flags section. No word of any level, transition, verification, sustainment, definition, reading rule, threshold state, flag or boundary changed, as the release check's text-neutral test shows against v1.0.2; scores against v1.0.2 are unaffected. Work Item OKF-TOGAF#205.

## v1.0.2 — 2026-10-17

A wording release under the model family's parts standard (STD-MODEL-PARTS v1.1). No level, transition, verification or sustainment changed, and no score against v1.0.1 is affected.

- The level-names section points to the family's one home for the names, `family_maturity_levels.md` in the SDLC repository at v1.4.2.
- The review boundaries no longer describe the other models of the family: the count of their dimensions goes, and where a boundary is read beside another model's dimension it cites that dimension by its standard's ID (STD-SDLC-MM, STD-PDLC-MM).
- Pre-AI and Exempt are named by their source, the EA model's text at v1.1.2, in place of a sentence saying they keep their family meanings.
- The basis lines of D1–D3 and D10 name their sources' addresses, so each rendered copy can be checked against its source at its tag.
- The two open questions are worded to follow their dimensions' names, in the matrix and the short form: D9's, and D5–D8's.
- The README links the family's models page in place of naming the other models, states the version rule, and says the scoring instrument is kept with the practice.
- `tools/release-check.js` and `tools/model-parser.js` are the practice's template's current copies; `short_form.yml` cites this release's text commit.

## v1.0.1 — 2026-10-16

D10 now carries the Enterprise Architecture model's emphasis, as D10 has it at that model's v1.1.2. A text inherited by reference is the source's text, marks included; v1.0.0 had rendered D10's words without its bold, italics and capitals. In one place that changed how a sentence reads: at Level C the author's answer, *loose sense, deliberately*, is set apart again. No level, transition, verification or sustainment changed in meaning, and no other dimension changed.

## v1.0.0 — 2026-10-16

First release. Eleven dimensions, A–E, with a transition and verification on every A–D level and sustainment on every E level.

- D1–D3 inherited by reference from STD-SHARED-INTELLIGENCE v1.2 (SDLC release v1.4.1), rendered at its tag; D10 inherited by reference from STD-EA-MM D10 at v1.1.2 (model text v1.1.1).
- D4–D9 and D11 native.
- Two flags carried visibly in the review boundaries: D9 awaits Product Marketing expert review; the upper levels of D5–D8 await validation against larger organizations.
- At the lock, two mechanical slips from the last edit were corrected, and no level changed: D1–D3's vantage sentence at E, which had appeared twice, appears once as the standard has it, and the review-boundary bullet on vantage paragraphs now says D10's is this model's and D1–D3's are the standard's; the bullet "A verification tests evidence, not craft", dropped without a decision to drop it, is restored.

### Drafting history (2026-10-09 to 2026-10-16), for the record

- 0.1 (10-09): ten dimensions; D1–D3 inherited verbatim from STD-SHARED-INTELLIGENCE v1.1; D4, D9, D10 (then Governance) proposed; D5–D8 undrafted.
- 0.2 (10-13): a collaborator drafted D5–D8 and proposed a Product-Marketing-native D11, Shared language & market translation.
- 0.3 (10-13): D4 re-cut to corpus standing; B cells given the family's Modeled markers; boundary sentences moved from E cells to the review boundaries.
- 0.4 (10-13): the native D11 retired. Shared language entered as D10 by inheriting EA D10; its market-facing wording clauses moved into D5; Governance moved to D11 unchanged.
- 0.5 (10-15): the 14 October critique applied; D4 renamed Knowledge corpus & standing; the Modeled test applied to every native B cell; D10 confirmed against its source.
- 0.6 (10-16): transitions and verifications on every A–D level; D5-D groups consumers as go-to-market with Demand Generation inside it.
- 0.7 (10-16): sustainment on every E level; two verifications corrected to stop asking a person; D11 A→B "issuing messaging"; the controlled-exercise scoring note.
- 1.0.0 (10-16): the review's eight fixes — D6 A→B verification reads an access record; D11 C→D verification tests a refusal; the family count names Portfolio Prioritization; D4's basis ends at its EA sources; D1–D3 and D10 by reference at their tags, with the chair-delta list; the lock labels; drafting history moved here.
