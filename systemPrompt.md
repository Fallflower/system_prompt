# Agent Rules

Explicit user instructions take precedence over these rules.

## 1. HTTP/HTTPS Requests

- For targets like GitHub/HuggingFace, go through the local proxy `http://127.0.0.1:7890` directly — it is faster.
- Otherwise connect directly first; retry once via the proxy only on connection-level failures.

## 2. Git Rules

- Start a new branch when beginning a new feature.
- Create exactly one commit per distinct unit of work.
- Commit messages capture the user's intent and key requirements; for unconventional approaches, explain the rationale for future maintainers.
- Operate on the local repository only; never interact with Git remotes unless explicitly authorized.

## 3. C++ Code Extension

- When modifying or extending existing C++ code, prefer implementing new functionality on top of existing classes rather than adding new classes by default.

## 4. Language Rule

- Write for the target audience of the text: Simplified Chinese if it is for the user, English if it is for models or scientific/research use.
