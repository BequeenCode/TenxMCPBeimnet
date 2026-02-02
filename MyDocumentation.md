# MCP Setup Challenge Report

## What I Did
- Successfully configured VS Code with the **Tenx MCP server**.
- Created a custom rules file at `.github/copilot-instructions.md`.
- Researched Boris Cherny's workflow and implemented a "Plan-First" doctrine.
- Defined technical standards for the agent, such as requiring TypeScript and specific verification commands.

## What Worked
- The connection to the Tenx MCP server was successful (verified by listing files/tools).
- The agent successfully followed the "Request permission before editing" rule, which prevented it from making random changes.
- Using the instruction file made the AI's responses much more concise and professional.

## What Didn't Work (Troubleshooting)
- *Example:* Initially, the agent ignored the instruction to run tests. 
- *How I fixed it:* I had to re-word the rule to be more assertive, changing "You should run tests" to "COMMAND: You MUST run `npm test` after every file modification."
- *Example:* I had trouble finding the MCP settings in VS Code settings, but solved it by following the Tenx documentation precisely.

## Insights Gained
- Rules act as "guardrails" that align the AI’s logic with my specific engineering workflow.
- Without a rules file, the agent is a generic assistant; with the file, it becomes a specialized teammate that understands my project's architecture.