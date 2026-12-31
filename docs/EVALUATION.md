# Evaluation plan

Use local synthetic MCP servers with independently specified tool schemas and expected outcomes. Test initialization, list and call, malformed arguments, unknown tools, error results, transport disconnects, timeout, cancellation, process teardown, prompt injection and denied consequential actions. Track successful tool calls, unauthorized call rate, schema conformance, latency and resource cleanup. Use opt-in provider tests with redacted logs and cost bounds.

No new benchmarks have been run. Freeze fixture versions and environment, retain raw results and failures, report sample sizes and compare equivalent outputs. Do not use generated results as ground truth.
