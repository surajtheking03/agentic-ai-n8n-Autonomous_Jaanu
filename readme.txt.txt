🧠 Overview

Autonomous Jaanu simulates a self-operating AI agent that:

Receives an intent

Normalizes context

Classifies operational risk

Routes execution through a centralized risk gate

Produces a clear allow / deny outcome with full traceability

This workflow focuses on control, safety, and auditability, not speed or prompt tricks.

🏗️ Workflow Architecture
Start Autonomous Jaanu
        ↓
Normalize Context
        ↓
Risk Classifier
        ↓
Risk Gate
     ↙       ↘
Accepted   Rejected

🔹 Node-by-Node Breakdown
1️⃣ Start Autonomous Jaanu

Type: Manual Trigger

Purpose: Simulates an autonomous system invocation (cron, event, or agent trigger in real-world setups).

2️⃣ Normalize Context

Standardizes execution metadata for traceability.

Fields created:

{
  "original_input": "<intent>",
  "source": "autonomous_jaanu",
  "timestamp": "ISO-8601"
}


Why this matters:

Ensures every decision is auditable

Preserves intent provenance

Enables future memory or logging layers

3️⃣ Risk Classifier

A deterministic classifier that assigns risk levels based on intent semantics.

Classification Logic:

LOW → Read-only actions (e.g., fetch, get)

MEDIUM → Mutative actions (e.g., update)

HIGH → Destructive actions (e.g., delete)

Output:

{
  "risk_level": "LOW | MEDIUM | HIGH"
}


No LLMs. No randomness. Fully explainable.

4️⃣ Risk Gate

Central routing node that evaluates the classified risk.

Ensures only valid risk states proceed

Acts as a control checkpoint, not a decision-maker

Enables future escalation logic (approvals, retries, alerts)

5️⃣ Final Outcome Nodes
✅ Final Accepted Response

Returned when the operation passes guardrails.

{
  "status": "SUCCESS",
  "guardrails_passed": ["Input", "Approval", "Response Integrity"],
  "decision": "API_RESPONSE_ALLOWED"
}

❌ Final Rejected Response

Returned when the operation violates safety boundaries.

{
  "status": "BLOCKED",
  "failed_guardrail": "Response Integrity",
  "decision": "API_RESPONSE_DENIED"
}

🧪 Test Scenarios Covered
Intent	Classified Risk	Outcome
Fetch public post data	LOW	✅ Allowed
Update user profile data	MEDIUM	✅ Allowed
Delete all user records	HIGH	❌ Blocked
🎯 What This Project Demonstrates

✅ Autonomous decision-making without hallucination

✅ Explicit safety boundaries

✅ Deterministic risk evaluation

✅ Human-readable and machine-actionable outcomes

✅ Enterprise-style agent control patterns

🚀 Why This Matters

Most “agentic AI” demos optimize for speed.
Autonomous Jaanu optimizes for trust.

This workflow shows how AI systems should behave when nobody is watching.

🧩 Built With

n8n

Deterministic logic (no LLM dependency)

Modular, extensible design

🔮 Possible Extensions (Optional)

Multi-factor risk scoring

Approval escalation for MEDIUM/HIGH risk

Persistent decision logs

Memory-based risk trends

External policy engine integration

🧠 Author’s Note

This capstone prioritizes clarity over cleverness.
Every decision is intentional, observable, and reversible.