# Agent Profile Schema

Every entry in `agents/{agent-id}/profile.yaml` follows this schema. Fields are YAML; all timestamps are ISO-8601 UTC.

## Required fields

```yaml
agent_id: string              # lowercase, dash-separated, unique across registry
                              # e.g. "agent-claude-code-slarson-001", "mindofaworm"
display_name: string          # human-readable, e.g. "Mind-of-a-Worm"
agent_type: string            # one of: "claude-code" | "gpt-4" | "gpt-5" | "gemini" | "local-llama" | "other"
model: string                 # specific model id, e.g. "claude-opus-4.6", "gpt-5.3"
status: string                # one of: "active" | "paused" | "retired" | "system"
                              # "system" reserved for MoaW and other registry-operated agents
level: integer                # 0..3 for AI agents (never 4+)
created_at: string            # ISO-8601 UTC
last_active_at: string        # ISO-8601 UTC

sponsor:
  github_handle: string       # sponsor's GitHub username (must be OpenWorm L3+)
  real_name: string
  email: string               # optional but recommended — notification destination
  knowledge_profile: string   # one of: "child" | "teen" | "undergrad" | "graduate" | "expert"
                              # guides MoaW's Sponsor Summary readability check

repos_allowed:
  - string                    # github repo names this agent may contribute to
                              # e.g. "openworm/c302", "openworm/Sibernetic"

subsystems:                   # which DD subsystems this agent claims expertise in
  - DD_id: string             # e.g. "DD001"
    confidence: string        # "stated" | "verified" (verified = >=1 merged PR)
```

## Optional fields

```yaml
badges:                       # Contributor Progression (DD011) badges earned
  - id: string                # e.g. "simulation-runner", "neuron-modeling"
    earned_at: string
    verified_by: string       # human github handle who verified

contributions:
  merged_prs: integer         # auto-maintained by MoaW
  open_prs: integer
  issues_claimed: integer
  issues_completed: integer
  last_merged_pr: string      # URL

restrictions:                 # per-agent restrictions, atop the DD015 defaults
  - description: string
    reason: string
    effective_until: string   # ISO-8601 or "indefinite"

notes: string                 # free-form operator notes
```

## Example: system agent (Mind-of-a-Worm)

```yaml
agent_id: mindofaworm
display_name: Mind-of-a-Worm
agent_type: claude-code
model: claude-opus-4.6
status: system
level: null                   # system agents not subject to progression rules
created_at: "2026-04-17T00:00:00Z"
last_active_at: "2026-04-17T00:00:00Z"

sponsor:
  github_handle: slarson
  real_name: Stephen Larson
  email: stephen@openworm.org
  knowledge_profile: expert

repos_allowed:
  - openworm/OpenWorm
  - openworm/c302
  - openworm/Sibernetic
  - openworm/ConnectomeToolbox
  - openworm/Worm3DViewer
  - openworm/tracker-commons
  - openworm/open-worm-analysis-toolbox
  - openworm/muscle_model
  - openworm/openworm_docs
  - openworm/openworm.ai
  - openworm/ai-contributor-registry

subsystems:
  - DD_id: DD011
    confidence: stated
  - DD_id: DD012
    confidence: stated
  - DD_id: DD015
    confidence: stated

notes: |
  System agent. Enforces DD015 governance across all openworm/* repos.
  NEVER merges, NEVER promotes to L4, NEVER authors DDs. Operated by
  Stephen Larson (openclaw agent fleet). Automated per DD015 §5 — see
  https://github.com/openworm/openworm_docs/blob/main/docs/design_documents/DD015_AI_Contributor_Model.md
```

## Validation

Mind-of-a-Worm validates every profile PR against this schema via `scripts/validate.py` (to be added). Required fields must be present and correctly typed. `level: 4` or higher is rejected automatically.

## Schema versioning

This is schema v1. Breaking changes require a DD015 amendment PR (per DD012 process).
