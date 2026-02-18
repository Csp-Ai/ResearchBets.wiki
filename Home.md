Welcome to the ResearchBets Wiki

ResearchBets is not a sportsbook.
It is not a picks-selling app.
It is not a gambling product.

ResearchBets is a Decision Intelligence Terminal for sports markets.

Its purpose is to structure uncertainty, measure edge, and build a compounding intelligence engine around betting markets.

1. Terminal Thesis

ResearchBets exists to answer one question:

Where does the model disagree with the market, and is that disagreement statistically meaningful?

Every feature in this repository must support:

Structured research orchestration

Transparent reasoning

Measurable edge

Traceable decisions

Calibration over time

If a feature does not strengthen decision clarity or measurement integrity, it does not belong.

2. Product Positioning

ResearchBets is:

A Bloomberg Terminal for sports betting research

An anonymous-first intelligence layer

A telemetry-driven decision engine

A compounding insight graph

It is not:

A prediction bot

A hype engine

A tout service

A “lock of the day” generator

All outputs must express uncertainty, evidence, and fragility.

3. Architectural Doctrine

ResearchBets follows these principles:

A. Deterministic First

Demo fallbacks are deterministic

IDs are reproducible (createInsightId)

Insight decay is explicit

Outcomes are measurable

No hidden randomness in production decision surfaces.

B. Contract Over Convenience

All terminal-facing APIs must return:

{
  ok: boolean,
  data?: any,
  degraded?: boolean,
  source?: string,
  error_code?: string
}


No ad-hoc envelopes.

All schemas must be validated (Zod or equivalent).

C. Trace Continuity

Every meaningful action:

Generates or carries a trace_id

Emits ui_action_* events

Emits system lifecycle events

Can be replayed deterministically

If a CTA drops trace continuity, it is broken.

D. Runtime Abstraction

Persistence flows through:

RuntimeStore abstraction

Memory store for local iteration

Supabase store for production

No business logic should depend directly on a specific database.

E. Observability as a Feature

Every major system action is:

Event-emitted

Traceable

Persisted

Replayable

Telemetry is not analytics garnish.
It is the backbone of the intelligence engine.

4. Core System Components
Insight Graph

Structured nodes containing:

Model vs market deltas

Fragility variables

Confidence bands

Decay half-life

Evidence links

This is the foundation of compounding intelligence.

Decision Card

The canonical decision surface.

Must include:

Market implied probability

Model implied probability

Delta

Confidence

Volatility classification

Fragility drivers

Guardrail disclaimer

No picks without structured context.

Measurement Engine

Tracks:

Calibration buckets

Closing Line Value

Realized edge

Disagreement score

Confidence vs outcome

ResearchBets compounds through measurement discipline.

Live Intelligence Layer

Provides:

Market implied probabilities

Cached quick model probabilities

Freshness metadata

Delta framing (“Delta is not a pick”)

Degraded fallback handling

No call storms. No API spam.
Polling must respect freshness and visibility.

5. Engineering Guardrails

The following are non-negotiable:

Odds format must be explicit (American / Decimal)

Settlement math must be correct

No deterministic ROI misrepresentation

No promise language in user-facing copy

All deltas must include guardrail language

Evidence gating required before directional claims

Trust > velocity.

6. The Moat

ResearchBets’ defensibility is not prediction accuracy alone.

It is:

Deterministic insight memory

Outcome-linked calibration

Traceable research snapshots

Decision replay transparency

Compounding edge realization tracking

This becomes a market intelligence engine that improves as usage grows.

7. What “Done” Looks Like

A complete lifecycle:

User views Decision Card

Recommendation stored with decision_id

Closing line snapshot attached

Outcome ingested

Edge realized calculated

Calibration bucket updated

Insight decay adjusted

Transparency report updated

If any of these steps are missing, the flywheel is incomplete.

8. Development Philosophy

When adding features:

Ask:

Does this strengthen decision clarity?

Does this improve measurement fidelity?

Does this preserve trace integrity?

Does this compound insight memory?

Does this respect cost discipline?

If not, reconsider.

9. Near-Term Strategic Focus

Current priorities:

DecisionCard v1 consistency across Live + Research

Odds semantics normalization

Canonical game registry enforcement

Freshness metadata + polling discipline

Measurement event dictionary enforcement

10. Long-Term Vision

If executed properly, ResearchBets becomes:

A predictive market intelligence layer

A bettor analytics engine

A quantified decision support platform

A foundation for structured prediction markets

This is bigger than parlays.
