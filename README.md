🤖 TechDocs Agent Mermind, Technical Documentation Generator TechDocs Agent is a specialized custom agent for GitHub Copilot Chat. It performs a deep scan of your repository to automatically generate a professional, exhaustive TECHNICAL-DOCS.md file.

📋 System Requirements To ensure the agent functions correctly, verify that your environment meets these standards:

VS Code: Version 1.99 or newer

GitHub Copilot Chat: Extension version 0.27 or newer

Subscription: Active GitHub Copilot plan (Individual, Business, or Enterprise)

🚀 Installation Guide Follow these steps to add the agent to your project:

Prepare the Structure In the root directory of your repository, create a directory for agents. The path should look like this:
.github/agents/

Create the Definition File Inside the newly created folder, create a file named:
tech-docs.md

Configuration Open the created file and paste the full agent definition (the YAML header and instructions) that we prepared earlier in our conversation.

Activation (Optional) You can add the file to your repository so other team members can use it:

Execute: git add .github/agents/tech-docs.md Execute: git commit -m "feat: add TechDocs Agent"

🛠️ How to Use the Agent Step 1: Initialize Workspace Open the entire repository folder in VS Code (File → Open Folder...). The agent requires access to the full project context.

Step 2: Open Copilot Chat Use the shortcut Ctrl + Shift + I (Win/Linux) or Cmd + Shift + I (Mac), or click the Chat icon in the sidebar.

Step 3: Select the Agent In the chat window, type the @ symbol or select the following entry from the agent list:

@TechDocsAgent

Step 4: Issue a Command Type the desired command in the chat box and press Enter.

⌨️ Available Commands Full Generation Type the command full to generate all 13 documentation sections in a single pass.

Section Generation (Granular) If you wish to generate or update only a specific part, use one of the following commands:

overview — Project overview (tech stack, scripts, requirements)

architecture — System architecture (ASCII diagrams, layers, data flow)

structure — Project structure (directory tree, naming conventions)

data-model — Data model (types, enums, relationships, schemas)

components — UI components (hierarchy, props, logic)

state — State management (store, actions, middleware)

api — API layer (endpoints, services, interceptors)

integrations — External integrations and CI/CD

security — Security (auth, tokens, validation)

ux — Design decisions (styles, UI libraries, accessibility)

changelog — Change history generated from Git logs

glossary — Domain and technical terminology glossary

todos — Task list, technical debt, and suggestions

⚙️ How It Works The agent doesn't just list files; it performs an intelligent analysis:

Configuration Analysis: Reads files like package.json, tsconfig, or vite.config.

Structural Audit: Maps directories and identifies project patterns.

Dependency Mapping: Traces imports to understand module relationships.

Logic Extraction: Analyzes interfaces, models, and database schemas.

Historical Context: Reviews commit history for the Changelog section.

🔄 Updates and Idempotency The agent is designed to manage the output file intelligently:

If TECHNICAL-DOCS.md does not exist — it will be created from scratch.

If you call a specific command (e.g., api) — the agent will overwrite only that specific section, leaving the rest of the document untouched.

This allows you to keep documentation up to date after every code change.

🔍 Troubleshooting Agent not visible: Ensure VS Code is updated (1.99+) and the file is located exactly at .github/agents/tech-docs.md.

Timeout Error: For very large projects, avoid the full command. Instead, generate sections one by one (e.g., start with overview).

Unreadable Diagrams: Open the Markdown Preview in VS Code (Ctrl + Shift + V) to correctly display ASCII diagrams.

📂 File Structure After Installation Below is the correct installation layout in your repository:

Root Repository Directory/ ├── .github/ │ └── agents/ │ └── tech-docs.md (Agent Definition) ├── src/ (Your Source Code) ├── package.json └── TECHNICAL-DOCS.md (Generated Result)
