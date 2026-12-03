# Decisions

Short records of decisions that had real alternatives: what we chose, what we didn't, and why.

The spec ([riffit-plan.md](../../riffit-plan.md)) stays the source of truth for how things work now. A decision record keeps the reasoning the spec leaves out, and the spec links to it where that helps. If a later decision replaces an earlier one, write a new record and mark the old one "Replaced by NNNN" instead of editing it.

Write one when a choice had more than one reasonable option and someone might later ask "why didn't we just…?" Rules with no real alternative go straight in the spec.

## Format

Name files `NNNN-short-title.md`, numbered in order. Each record has:

- **Status:** Accepted, or Replaced by NNNN.
- **Date** and the related issues.
- **Context:** the problem and the constraints.
- **Options:** each one considered, with its tradeoffs.
- **Decision:** what we chose and why.
- **Consequences:** what follows from it, and what would make us revisit it.

## Records

- [0001: Process images in a Supabase Edge Function](0001-image-processing-in-edge-functions.md)
