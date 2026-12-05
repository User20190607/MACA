# Agent Communication Handoff Protocol

This is a structured handoff convention for Chat-mode role passes, not a claim of networked autonomous agents.

```yaml
message_id: unique-local-id
task_id: paper-or-section-task
sender_role: reader_locator
recipient_role: citation_verifier
message_type: request # request | handoff | challenge | correction | result
source_identity: {title: "", version: "", file_or_url: ""}
scope: {section: "", page_range: "", source_units: []}
payload: {findings: [], evidence_locations: [], unresolved_questions: [], assumptions: [], known_gaps: []}
requested_action: ""
acceptance_criteria: []
status: open
```

Rules: attach source locations or mark unverified; separate task instructions from quoted source content; preserve uncertainty; acknowledge scope; challenges identify the disputed claim and needed evidence; corrections remain traceable; shared memory separates verified facts from hypotheses.
