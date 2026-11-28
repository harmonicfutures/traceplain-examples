# Reviewing pre-execution tool decisions in GenAI traces

A tool approval or denial happens at a different point in the workflow from tool execution. Keeping those stages separate helps reviewers avoid treating permission to act as evidence that an action occurred.

This is a review method, not an OpenTelemetry schema or a claim that a proposed convention has been accepted. The OpenTelemetry GenAI proposal for a `gen_ai.tool.call.decision` event remains [open](https://github.com/open-telemetry/semantic-conventions-genai/pull/535) as of this guide's publication. Check the current upstream status before relying on its names or requirements.

## The boundary to inspect

Use one proposed tool call as the review unit. Ask which of these states the available records actually support:

1. **Proposed** — a model or runtime produced a concrete tool request.
2. **Approval pending** — a policy or human gate suspended that request.
3. **Decision recorded** — the gate allowed, denied, or left the request awaiting approval.
4. **Execution observed** — a tool handler or tool span was actually entered.
5. **Result observed** — a response or error was recorded for that execution.
6. **Effect verified** — separate evidence confirms the intended state change or external effect.

These are not interchangeable. An approval decision can precede execution; a denial can correctly have no execution span. An allow decision means only that the gate permitted the request to proceed. It does not prove the runtime invoked a handler, received a result, or changed anything.

## Synthetic example

The following rows are illustrative only; they are not real telemetry or an assertion about a required event shape.

| Time | Record | What it supports | What it does not prove |
| --- | --- | --- | --- |
| 10:02:11.100 | Proposed `write_file(path="draft.txt")`; call id `call-17` | A request was recorded | That approval was requested or execution began |
| 10:02:11.180 | Approval gate: `require_approval`; call id `call-17` | The request is waiting for an external decision | That a person reviewed it or that it was allowed |
| 10:02:16.004 | Decision: `deny`; call id `call-17` | A denial was recorded for the correlated request | That every runtime can reliably emit the same id |
| — | No matching execution record found | No matching execution is visible in this dataset | That execution was impossible; records may be missing or sampled |

For an approved path, apply the same test: an `allow` record is not an execution record. Look for a matching execution event or span before stating that the tool ran. Then inspect the result separately. If the question concerns a real-world effect, seek independent verification such as a read-back or system audit record; a tool's success message is still a recorded claim unless the effect itself was checked.

## A bounded review procedure

- **Fix the scope.** Choose one tool-call proposal and preserve the exact time window, trace context, and available correlation fields.
- **Read records in order.** Separate proposal, gate state, explicit decision, execution, result, and downstream verification. Do not infer missing stages from later text.
- **Correlate cautiously.** Use a shared tool-call identifier when the producer supplies one and its meaning is documented. If it is absent, ambiguous, or regenerated between systems, do not join records by tool name or nearest timestamp alone. Keep the relationship unknown.
- **Check the negative path.** A denial should not be described as a failed execution. Absence of a matching execution record is evidence only about the inspected dataset; sampling, export loss, or instrumentation gaps may explain the absence.
- **Keep claims distinct.** “The agent says it wrote the file,” “the runtime recorded an allow decision,” and “a read-back confirms the file contents” are different statements with different evidence.
- **Record limits.** Note sampling, partial export, clock uncertainty, missing identifiers, and whether the observation came from a test harness or production. Do not turn a single trace into a universal runtime guarantee.

## Evidence, claims, and unknowns

A useful handback can state:

- **Evidence:** an explicit denial is present for the proposal identifier; no matching execution record is present in the inspected export.
- **Claim:** the agent transcript says the operation was cancelled.
- **Unknown:** whether another exporter or runtime log captured an execution outside this export.

An explicit decision event can make the boundary easier to inspect, but it is not a complete audit trail. Instrumentation, correlation, sampling, and downstream verification still matter. Treat upstream conventions as proposals until their status and version are checked, and avoid using these records alone for billing, compliance, or a security conclusion.

For browser-local review of supported agent records, see [Traceplain](https://traceplain.zakgov.com/?utm_source=github&utm_medium=examples&utm_campaign=otel-pre-execution-decision-review-v1). Keep private traces local; this guide uses no imported customer data.
