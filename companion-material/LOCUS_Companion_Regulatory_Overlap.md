**A Note in Passing**

**Where LOCUS Happens to Overlap with Current Regulation**

*Companion material, not part of the numbered corpus. Verified as of July 2026; not legal advice. Re-verify before any external use, and in any case before January 2027 — treat as provisional if unreviewed past that date.*

This note is offered in passing: regulation follows, structurally, from the jurisdictional problem LOCUS addresses — a matter of sequence, not of standing.

LOCUS was not built for the EU AI Act, NIST's AI RMF, or any current compliance vocabulary.

It was built from a simpler premise: delegation must not dissolve authority.

This is an architectural comparison, not a conformity assessment or legal opinion.

Regulatory frameworks are contingent instruments. They respond to institutional cycles, political constraints, sectoral pressures, and temporary vocabularies. LOCUS does not.

LOCUS is built from invariants: Potentia, Potestas, LIMES, AIsight, proportionality, revocation, and executive return.

Where current regulation converges with LOCUS, the convergence is unsurprising. The convergence is structural, not genealogical. Regulation approaches from obligation what LOCUS derives from architecture.

Where current regulation diverges, the divergence is not treated here as a defect in LOCUS. Compliance language may shift. The jurisdictional threshold remains.

**A wider glance: the same shape, several institutional choices**

Four jurisdictions, each betting differently on how much of this belongs in binding law. The comparison is structural rather than exhaustive — the point is the shared shape, not the fine print of any one of them.

**EU** — binding, prescriptive, risk-tiered. Covered below in detail, since it is the most codified and therefore the easiest to compare against directly.

**United States** — no comprehensive horizontal federal AI statute. NIST's AI RMF remains voluntary and functions as a common governance reference point across a growing patchwork of federal, state, and sectoral practice. Most relevant to LOCUS specifically: NIST's AI Agent Standards Initiative, and the related NCCoE concept paper, *"Accelerating the Adoption of Software and AI Agent Identity and Authorization,"* start from the practical fact that agents now require standards for identity, access, and authorization across tools and systems. That is adjacent to the LIMES question, asked from the standards side rather than the architecture side.

**United Kingdom** — principles-based, non-statutory so far. Five cross-sector principles (Safety, Transparency, Fairness, Accountability, Contestability), applied by existing sectoral regulators (FCA, ICO, MHRA, Ofcom) rather than one new law.

**Japan** — predominantly guidance-led and grounded in agile governance, currently expressed through METI's *AI Guidelines for Business* (Ver. 1.2, March 2026). Its current approach favors adaptable governance processes over a single comprehensive, prescriptive AI regime. This reading is, from the regulatory side, the same argument CORE makes for why it is built as invariant architecture rather than a compliance checklist — arrived at independently, for the same reason.

**What repeats across all four, in some form:** accountability resting with a human (Potestas / the Executive Locus); proportionality to risk and autonomy, not a flat rule (the Proportionality Principle; Soft/Workflow/Hard LOCUS); transparency or explainability as a stated goal (AIsight); a growing expectation of logged, traceable operation (Trace; VIII.B); and, at least in the EU and implicitly in NIST guidance, explicit concern about over-reliance on automated output (Hormetic Friction; Frictionless Dependency).

**What does not repeat, and what LOCUS does not attempt to cover:** fairness and bias-testing in outcomes appears across US state law, Japan's guidelines, the UK's principles, and the EU's data-governance obligations for high-risk systems (Article 10, applicable to the use cases enumerated in Annex III). LOCUS governs who holds authority over a decision. It does not adjudicate whether the decision, once made, is statistically fair across groups.

**A closer look: where the EU AI Act specifically lands**

The provisions examined below form part of the enacted Regulation. As of July 2026, their general application is scheduled from 2 August 2026, subject to the Regulation's transitional structure.

**Automation bias (Art. 14(4)(b)).** The Act requires human overseers to remain aware of the possible tendency to automatically rely or over-rely on the output of a high-risk AI system. This is not Hormetic Friction in LOCUS terms, but it names the same failure vector: over-reliance produced by fluent automated output.

**Proportional oversight (Art. 14(3)).** Oversight measures must be "commensurate with the risks, level of autonomy and context of use." This converges with the Proportionality Principle, and the Soft / Workflow / Hard LOCUS tiers provide one architectural answer to what "commensurate" should mean in practice — a question the Act itself leaves largely unspecified.

**Override and halt capability (Art. 14(4)(d)).** The human must be able to "decide, in any particular situation, not to use the high-risk AI system or to otherwise disregard, override or reverse" its output. This converges with Revocation and with the restoration of human control before consequential closure. LOCUS specifies the additional jurisdictional condition: Return occurs at LIMES.

**Automatic logging and traceability (Art. 12).** High-risk AI systems must technically allow automatic recording of events across the system's lifecycle, supporting traceability and post-market monitoring. This overlaps with Trace and VIII.B's telemetry taxonomy. VIII.B goes further than the Article requires, specifying tamper-evident immutability as an architectural property — that hardening is LOCUS's own, not the Act's.

**Continuous risk management (Art. 9).** The Act treats risk management as a continuous, iterative process across the lifecycle of a high-risk AI system, not as a one-time assessment. This is structurally adjacent to the ongoing function of Audit — CASE and HCASI evaluated per response rather than treated as a deployment-only check.

**Where the jurisdictional line actually falls, more narrowly than it first appears**

Some implementation guidance and compliance commentary tends to operationalize "meaningful operational intelligence" through confidence scores displayed alongside outputs, feature-attribution summaries, out-of-distribution warnings, and live model-performance dashboards. None of this is the Article's own text — Article 14 itself asks only that overseers can understand, monitor, interpret, and override — but it is the direction much practitioner guidance has taken.

Read at a glance, this practitioner direction can look like a divergence from AIsight. Read closely, most of it is not.

AIsight, as already specified in Satellite C, already produces something functionally close to a confidence indication and a reasoning summary — Discard Topography (what alternative was set aside, and why), Contextual Gravity (the dominant pressure shaping the response), and Teleological Vector (the purpose the system assumed it was serving). A confidence signal, digested into that structure rather than reported as a raw number, is not opposed to AIsight. It is close to what AIsight already does.

AIsight separates executive information from technical instrumentation. Confidence indicators, performance metrics, or model diagnostics may inform AIsight, but raw internal telemetry does not become executive visibility merely by being displayed.

The actual jurisdictional line is narrower and sits one layer deeper: **AIsight does not expose the computational substrate itself** — raw attention weights, token-level probability distributions, parameter-level feature attribution. That is not executive information. It is instrumentation, legible only to someone whose job is to read instrumentation, not to someone exercising authority over a decision. Where implementation guidance points toward that layer — a live dashboard of internal weights, rather than a digested account of what was decided and why — that is the one place LOCUS declines to converge.

And where that is the case, it is not treated here as a shortfall to correct. If a compliance reading of the Act insists on raw internal weights as the standard of "meaningful," the failure sits with a standard that has not yet distinguished information from instrumentation — the same distinction the Act's own critics have already raised, independently of LOCUS, when they note that Article 14 leaves "meaningful oversight" undefined. Dashboards satisfy an unexamined default. They do not, by themselves, satisfy the thing the Act is actually reaching for.

**Closing note**

None of this was engineered toward compliance. It was not the point, and it will not be maintained as a compliance artifact as the regulatory landscape moves — which it will, repeatedly, on a timeline this note has no intention of tracking.

If this correspondence lapses next year, LOCUS does not change.

That is the point of building from invariants rather than from compliance cycles.

A compliance patch plugs a hole.

LOCUS specifies the hull.
