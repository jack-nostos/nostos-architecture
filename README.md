# Nostos — Architecture Work Sample

*A rehab-protocol data platform for athletic trainers and the athletes they bring back.*

This repository shares the **architecture and data-model design** for Nostos, a personal build in the sports-medicine domain. It's published as a work sample: a look at how I approach data modeling, privacy boundaries, and platform design when the requirements are ambiguous and the constraints are real.

> **On the constraints.** Nostos is an unfunded solo build, so the design reflects deliberate constraint, not the ceiling of the approach. The interesting exercise was matching the architecture to that reality — holding less sensitive data *by construction*, deferring compliance cost until there's a concrete reason to cross it, and keeping the shared backend cheap and permissionless. Given a funded platform and a team, the tradeoffs move; the transferable part is the judgment about *which* tradeoffs fit *which* constraints.

---

## The problem

Athletic trainers manage rehab for large caseloads of athletes, largely on paper or in tools that leak at the seams — heavy documentation burden, awkward EMR handoffs, and no real visibility into whether an athlete actually did their protocol between sessions. Nostos is built around a trainer's actual day: build today's rehab fast, run and log the in-person session, export paste-ready documentation for an EMR (Healthy Roster, Epic), and — for remote athletes — hand out a protocol by QR scan and get adherence and pain data back in real time.

## The architectural core: keeping identifiable health data off shared infrastructure

The defining design decision is a hard **PHI boundary**. The shared backend stores only protocol content and adherence events, keyed to opaque tokens. The map from a token back to a real athlete lives **only on the clinician's own devices**, synced device-to-device via encrypted QR — never on the backend or any third party. Every athlete-identifying record stays off shared infrastructure *by construction*, which is what keeps individual use permissionless and the backend cheap and simple to operate.

This is a data-modeling and boundary-design problem before it's anything else, and it's the through-line of the whole document.

## Design principles

- **Minimize first, control second.** The strongest protection is the sensitive record never collected. Data minimization precedes access controls, not the other way around.
- **Compliance is a floor, not a ceiling.** Engineer to the stricter union of every framework that could apply (FERPA/HIPAA), regardless of which technically governs a given clinician.
- **Structured-first, free-text-tolerated.** Model the clinical signal as first-class structured entities (sessions, exercise actuals, modality events, a required completion-time pain scale); treat free text as a managed leakage channel, not the primary capture.
- **Defer cost to the moment it bites.** Compliance *apparatus* (BAA-grade backend, app-store presence) is a later gate; the *standard of care* for data actually handled is never deferred.
- **Semantic layer for downstream AI.** EMR exports are generated on-device in two formats, one deliberately structured as source material for a clinician's downstream LLM drafting step.

## Stack

Local-first TypeScript PWA (one codebase, clinician + athlete surfaces) · Supabase (Postgres + Row-Level Security + Edge Functions), holds no PHI · Drizzle ORM for schema-as-code + RLS · Dexie/IndexedDB for local state · Cloudflare Pages · capability-token model · strict CSP with zero third-party scripts on athlete pages.

## Full design document

The complete architecture doc — data inventory and risk map, technical architecture, full data model, MVP flows, and build plan — is included here as a PDF:

**[Nostos — Architecture Work Sample (PDF)](./Nostos_Architecture_WorkSample.pdf)**

*The document is lightly redacted: collaborator names replaced with roles, internal review-notes appendices removed. Architecture, data model, and reasoning are unchanged. This is design documentation, not legal, medical, or compliance advice.*
