# Correlating approval decisions across agent traces

A human decision may happen outside the process that paused an agent run. In that setup, the decision and the resumed execution can be recorded in separate traces. Review the relationship explicitly; do not infer that events share one trace just because they concern the same tool call.

This guide is a review method, not a required OpenTelemetry schema. The OpenTelemetry GenAI proposal for `gen_ai.tool.call.decision` remains open as of 5 December 2026. Treat the event and attribute names below as proposal-specific until upstream status and your SDK implementation are checked: [semantic-conventions-genai PR #535](https://github.com/open-telemetry/semantic-conventions-genai/pull/535).

## A synthetic cross-process example

Assume a worker pauses a run for approval, a web process records the reviewer’s choice, and the worker later resumes. The trace IDs can differ between these stages:

| Stage | Example record | Evidence it supports | What it does not establish |
| --- | --- | --- | --- |
| Worker pauses | `require_approval`, execution ID `run-42`, tool-call ID `call-17`, trace `trace-A` | A particular call was gated in the worker trace | That a person decided or that execution resumed |
| Reviewer decides | `allow` or `deny`, same execution and tool-call IDs, trace `trace-B` | A decision was recorded for the correlated call in another trace | That the worker received the decision or ran the call |
| Worker resumes | `resumed_from.id = approval-9`, execution ID `run-42`, trace `trace-C` | A worker slice reports resuming from the approval | That the tool executed or its result was correct |
| Tool execution | `execute_tool` with tool-call ID `call-17`, trace `trace-C` | A matching execution span was recorded | That the intended external effect occurred |

The identifiers and records above are synthetic. A real runtime may use a different shape or may not expose a stable identifier across processes.

## A bounded correlation check

1. **Scope one run and one proposed call.** Keep the time range and source datasets fixed. Do not combine records just because their tool names or timestamps look close.
2. **Check the ID contract.** Confirm what the producer means by the execution and tool-call IDs. If the same ID is absent, ambiguous, or regenerated at a process boundary, leave the relationship unknown; do not substitute a local row ID without documenting that choice.
3. **Search across traces.** A different trace ID is not by itself a broken relationship. Look for the documented correlation fields across the pause, decision, resume, and execution records. Record the trace IDs separately rather than presenting them as one continuous trace.
4. **Use both outcomes as controls.** For an allowed call, check whether a matching execution span appears and whether there is more than one. For a denied call, check whether any matching execution span is present in the inspected dataset.
5. **Separate absence from proof.** “No matching execution record found” is an observation about the available telemetry. Sampling, retention, propagation, or instrumentation gaps can hide records; it does not prove that execution was impossible.
6. **Verify effects independently.** If the question is whether a file, deployment, or external system changed, read back that target or consult its canonical audit record. Approval, a tool success message, and a recorded span are not independent confirmation of the resulting state.

## What this check can show

A passing synthetic test can show that a particular instrumentation path preserves identifiers and emits the expected decision/execution records across separate traces. It cannot show that all producers use the same ID contract, that a collector or backend joins those traces automatically, or that the downstream effect is correct.

The motivating Foreman example is explicitly opt-in TypeScript instrumentation. Its published traces are from Simulated mode with a mock model and in-memory exporter; they are not production or real-provider evidence: [implementation notes](https://github.com/karank2512/Foreman/blob/main/docs/OTEL.md), [simulated deny trace](https://github.com/karank2512/Foreman/blob/main/docs/otel-evidence/deny-path.json). Use those as an example of a test shape, not a conformance claim.

For a browser-local, evidence-labelled human review workflow, see [Traceplain](https://traceplain.zakgov.com/?utm_source=github&utm_medium=examples&utm_campaign=otel-cross-trace-approval-correlation-v1). Do not paste private traces into this guide or send them to a hosted service.

Campaign: `otel-cross-trace-approval-correlation-v1`.
