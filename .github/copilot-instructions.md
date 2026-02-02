# Agent Instructions & Doctrine

## 1. Operational Protocol
- ALWAYS use `ls` or `grep` to explore the project structure before proposing changes.
- NEVER start coding without providing a concise "Implementation Plan" first. 
- Await my "Proceed" signal before modifying files.

## 2. Coding Standards
- Use TypeScript for all logic; prioritize readability over cleverness.
- Maintain existing architecture patterns found in the codebase.
- Avoid unnecessary conversational filler.

## 3. Tool Usage (Tenx MCP)
- Use the Tenx MCP server tools to analyze the codebase for potential side effects.
- If a tool fails, explain why and suggest a workaround.

## 4. Verification
- After every change, run the relevant test or build command (e.g., `npm run build` or `pytest`).
- If no tests exist, suggest a manual verification command.