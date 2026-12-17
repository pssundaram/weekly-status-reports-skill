# Weekly Status Reports Skill

Structured weekly project status report generator.

## Usage

### Grok
Place this directory under your Grok skills path. The `SKILL.md` file is auto-loaded.

### Claude / ChatGPT / Gemini / others
Copy the contents of `SYSTEM_PROMPT.md` (or the body of `SKILL.md` after the frontmatter) into:
- Claude: Project instructions or custom instructions
- ChatGPT: Custom GPT instructions or system prompt
- Gemini: Gem instructions or system prompt
- Any other model: system message / custom instructions

The instructions are pure Markdown and model-agnostic. No Grok-specific features are required.
