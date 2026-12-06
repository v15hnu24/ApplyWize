# ApplyWize for coding agents

This repository is the ApplyWize agent skill. If you are an AI agent
(Codex, Cursor, Gemini CLI, Copilot, or any other) and the user asks you to
find jobs, tailor a resume, or apply with ApplyWize:

1. Read `skills/applywize/SKILL.md` and follow it step by step.
2. Load files from `skills/applywize/references/` only when a step points to
   them.
3. Connect to the ApplyWize MCP server at `https://mcp.applywize.co/mcp`
   (Streamable HTTP, OAuth). This is the only official address.

Never ask the user for a password or token, never spend credits without a
yes, and never submit an application for the user.
