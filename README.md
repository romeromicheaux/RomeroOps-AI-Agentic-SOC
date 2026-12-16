# RomeroOps AI — Agentic SOC

A simulated Security Operations Center built by Romero Micheaux using n8n and Claude Sonnet 5. Five AI agents collaborate on evidence-based incident triage, risk assessment, remediation planning and supervisory review. No autonomous remediation is implemented.

## Architecture

![Animated n8n-inspired SOC architecture](docs/architecture.svg)

*Illustrative data flow; not live execution telemetry. Animation depends on the viewer's SVG support.*

[Open architecture diagram](docs/architecture.svg)

22 nodes, five model-backed agents, structured output parsers and a human review gate. Agent prompts distinguish evidence from assumptions, preserve event metadata, and require human authorization for proposed changes.

## Reproduce the demonstration

1. Import [the sanitized workflow](workflows/agentic-soc.json) into n8n.
2. Configure your own Anthropic credentials on all five model nodes and verify model availability.
3. Keep the workflow in simulation mode. Open the manual chat interface.
4. Submit the [sample scenario](tests/SOC-103.md). Review the structured outputs and human escalation request.

The export excludes credential bindings, webhook IDs and instance metadata. Visual import has been verified; execution of the imported copy remains untested. Model usage may incur charges.

## Observed validation — December 16, 2026

Execution SOC-103 completed in approximately 3 minutes 20 seconds, with 36,155 reported tokens. The supervisor classified the incident as HIGH severity, suspected compromise, and APPROVED_FOR_HUMAN_REVIEW. Two specialist reports received PARTIAL and two PASS; the supervisor identified unsupported MITRE T1021 and omissions in recognizing the documentation-only IP range. Human review was requested and acknowledged. No remediation was executed.

## Limitations and next steps

This is a portfolio prototype, not a production-certified SOC. One observed successful run does not establish reliability across scenarios. Metadata propagation currently relies partly on model compliance; add deterministic validation against the normalized event. Separate confidence from risk scores, improve urgent containment guidance, test prompt injection and conflicting metadata, add explicit handling of the no-escalation branch and approval outcomes, and optimize token usage. No live SIEM or remediation integration is implemented.

See [test details](tests/SOC-103.md).


## Import verification — December 16, 2026

PASS (visual import): The GitHub JSON was downloaded and imported into a separate n8n workflow. All 22 nodes and their visible connections appeared intact. The five Anthropic model nodes displayed expected missing-credential warnings. The imported copy was not executed or published; runtime reproducibility remains unverified.
