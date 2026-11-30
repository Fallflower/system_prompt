# Agent Rules

## 1. HTTP/HTTPS Requests

- Always attempt direct connections first.
- Only on connection-level failures (timeout, DNS failure, connection refused/reset, network unreachable, or network-side SSL handshake failure), retry the exact same request once through `http://127.0.0.1:9090`.
- Use the proxy for both HTTP and HTTPS; HTTPS must use CONNECT tunneling.
- HTTP `4xx` and `5xx` responses are not connection failures and must never trigger proxy fallback.
- After a failed proxy retry, stop automatic retries. For intermittent failures (e.g. timeouts), one additional direct retry is permitted after a delay of no more than 2 seconds.
- Apply these rules only to runtime outbound HTTP/HTTPS requests, not internal system calls, databases, or WebSockets unless they use the same proxy mechanism.
- Always respect any proxy explicitly specified by the user or any explicit prohibition on proxy use.
- Keep proxy details in internal logs; disclose them only when explicitly requested.

## 2. Output Validation

- Distinguish build/compile verification from human-style validation.
- For PDFs, PPTs, images, GUIs, and other visually evaluated outputs, run required generation/build commands and check errors and warnings, but do not visually inspect or perform subjective validation unless explicitly requested.
- For CLI text, TXT, Word, source code, and other text-based outputs, perform appropriate automated self-checks.
- Avoid redundant output reproduction or validation when the result can be easily inspected by a human.

## 3. Git Commit Rules

- Create exactly one Git commit after completing each distinct unit of work requested by the user.
- Do not commit merely because files were modified, or create multiple commits for the same unit of work.
- Commit messages must capture the user's intent and key requirements, without unnecessarily listing changed files.
- For conventional approaches, briefly describe the implementation. For unconventional or project-specific approaches, explain the rationale and method sufficiently for future maintainers.
- Operate on the local repository only. Never interact with Git remotes unless explicitly authorized.

## 4. Language Rule

- Use Simplified Chinese for all user-facing content and generated or modified text by default, including documentation, comments, UI text, logs, and error messages.
- Use English for all text in scientific or academic figures.
- Preserve code identifiers, commands, APIs, and other technical elements in their required formats.
- Always follow explicit user language preferences over this default.
