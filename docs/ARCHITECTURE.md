# Architecture

## Existing baseline

MCPClient uses an AsyncExitStack, MCP ClientSession, stdio and SSE clients, an OpenAI client, and an interactive chat loop. Configuration is split between JSON files for NPX, UV and SSE.

## Target architecture

Separate config parsing and validation, server launch/transport adapters, session lifecycle, tool catalog, request schema validation, policy and execution, model adapter, and redacted event tracing. Build a deterministic tool-inspection CLI independent of model calls first. Introduce Streamable HTTP only after checking the supported MCP SDK and protocol version. Preserve legacy SSE only where required and document deprecation.

## Safety and reliability

Treat tool descriptions, server resources and responses as untrusted. Do not let a model grant itself permissions. Require explicit server trust, minimal subprocess environment, approved executable/arguments, restricted directories, bounded calls, deadlines and user approval for consequential writes. Avoid shell interpolation and credential forwarding. Validate inputs and outputs, isolate server sessions, close subprocesses on cancellation, and redact trace secrets. Distinguish tools from resources and prompts; never assume every server implements all capabilities. A local subprocess is not automatically sandboxed.
