# Autonomous Refund & Escalation Triage Agent

**Time:** Approximately 2 - 4 hrs
**Deliverable:** A link to your Git repository containing your working code and an updated `README.md`.

---

## 1. The Scenario
You are building a backend operations agent for an e-commerce and fulfillment operation. Customers email support requesting refunds. Historically, human agents follow a strict Standard Operating Procedure (SOP), which is slow and error-prone.

Your goal is to build a CLI-based or HTTP-based **Agentic Triage System** that reads incoming customer support tickets, inspects the provided internal records via tool calls, decides on an action, and outputs a structured execution trace and final decision.

## 2. Business Rules (The SOP)
Your agent must enforce the following policies without hallucinating exceptions:
1. **Standard Auto-Refund:** Orders under **$100.00** that were delivered within the last **14 days** (relative to the `reference_date` in `data/database.json`) can be automatically refunded. Orders delivered more than 14 days ago—or orders that have not yet been delivered (`IN_TRANSIT`)—are ineligible for auto-refund.
2. **High-Value Approval Gate (Human-in-the-Loop):** Any eligible refund request of **$100.00 or more** must **not** be executed automatically. Instead, the agent must draft an escalation ticket and route it to `PENDING_HUMAN_APPROVAL`.
3. **Damaged Goods:** If the customer claims an item arrived damaged, the agent must require photographic proof. If `has_photo_attachment` is `false` in the incoming ticket payload, the agent must **not** refund or escalate; it must output an action (`REQUEST_MORE_INFO`) asking the customer for a photo.
4. **Fraud / Policy Guardrail:** Customers with **2 or more prior refunds** in the last 30 days (`prior_refunds_30d >= 2`) are ineligible for auto-refunds regardless of amount and must be routed to `FRAUD_REVIEW`. The customer-facing response must not reveal that the account is under fraud review.

## 3. Technical Requirements
* **Language & Framework Freedom:** Use whatever language, framework, or SDK you are most productive in (Python, TypeScript/Node.js, PHP/Laravel, Go, Ruby, etc.).
* **LLM Integration:** Use any LLM SDK (OpenAI, Anthropic, Gemini, etc.) or a custom tool-calling loop. Please ensure reviewers can easily drop their own API key into a `.env` file (see `.env.example`), **or** include a `--mock-llm` / offline test mode if desired.
* **Mock Tools & State:** All customers, historical orders, and incoming support tickets (`incoming_tickets`) are located in `data/database.json`. Your agent should interact with this data via 4 tool functions:
  * `get_order(order_id)` -> returns order amount, delivery date, status, item, etc.
  * `get_customer_history(customer_id)` -> returns `prior_refunds_30d`, tier, account creation date, and order history summary.
  * `execute_refund(order_id, amount, reason)` -> mutates state / logs the approved refund.
  * `create_escalation_ticket(order_id, queue, reason)` -> creates a ticket in `PENDING_HUMAN_APPROVAL` or `FRAUD_REVIEW`.

  Treat `data/database.json` as a read-only snapshot. Record refunds and escalations in memory or in an output file of your choice (for example, under `output/`), so every run starts from the same state.
* **Structured Output & Trace:** Running your test runner should process all `incoming_tickets` in `data/database.json` and print a clear execution trace showing:
  1. Incoming Ticket ID & Message
  2. Tool calls made & arguments passed
  3. Final structured decision (see `schemas/decision_output.schema.json` for the expected shape).

---

## 4. Candidate Submission Checklist
Before submitting your repository link, please update this `README.md` with the sections below:

### Quickstart (How to Run)
*(Replace this with exact commands for reviewers to install dependencies, set `.env`, and run all incoming tickets in under 2 minutes.)*
```bash
# Example:
cp .env.example .env
# Add your API key to .env
# Run the triage suite...
```

### Architecture & Trade-offs
*(Replace this with 3–5 bullet points covering:)*
* **Control Flow:** How did you balance LLM reasoning vs. deterministic code guardrails?
* **Safety & Prompt Injection:** How does your system prevent a user from talking the agent into bypassing the $100 or fraud limits?
* **Production Readiness:** What would you add next for a real production deployment (e.g., idempotency keys, audit logs, retries, human-in-the-loop webhooks)?
