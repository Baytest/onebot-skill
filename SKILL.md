---
name: onebot-11
description: OneBot 11 standard reference for chatbot adapter development, API compatibility checks, message segment formatting, event payload handling, communication protocols, authorization, and migrations from CQHTTP-compatible implementations. Use when Codex needs to answer or implement anything related to OneBot 11 APIs, events, messages, HTTP/WebSocket transports, or compatibility behavior.
---

# OneBot 11

Use this skill to work with the OneBot 11 standard. Keep answers and implementations anchored to the reference files in `references/`.

## Reference Map

- For background, goals, and the document index, read `references/overview.md`.
- For HTTP, HTTP POST, WebSocket, reverse WebSocket, and authorization behavior, read files under `references/communication/`.
- For message formats and message segment types, read files under `references/message/`.
- For API invocation rules, public APIs, hidden APIs, async calls, and rate-limited calls, read files under `references/api/`.
- For message, notice, request, and meta event payloads, read files under `references/event/`.

## Workflow

1. Identify which OneBot 11 surface the task touches: communication, messages, APIs, or events.
2. Read the smallest relevant reference file before answering or editing code.
3. Preserve the field names, action names, data types, and examples from the references.
4. When implementing protocol support, validate both request/response shape and compatibility behavior against the relevant reference section.
5. When explaining the standard, cite the specific reference area used, such as public API, message segment, or notice event.

## Implementation Notes

- Treat `message` parameters as accepting string messages, message segment arrays, or a single message segment object unless a reference states otherwise.
- Remember that all APIs can use `_async` and `_rate_limited` suffix forms; these return `status: async`.
- Prefer exact OneBot 11 terminology in user-facing explanations: API, action, message segment, event, notice, request, meta event, HTTP, HTTP POST, forward WebSocket, reverse WebSocket.
- For incomplete or implementation-specific behavior, distinguish the OneBot 11 standard from adapter extensions.
