# Architecture

## Product framing

- Industry: reliability engineering
- Core problem: Reliability and security engineers need an operator board that turns fuzzing signal into release decisions, recurring defect patterns, and escalation actions.
- Upstream source: google/clusterfuzz

## Stack

- FastAPI service for manifest and signal endpoints
- 3D static landing page for GitHub Pages in `docs/`
- Docker and Compose for local packaging
- GitHub Actions smoke workflow
