# PromptForge

**A community-powered collection of practical AI prompts and workflows.**

PromptForge is an open-source library of reusable prompts, agent instructions, and AI-assisted workflows for developers and creators.

Our goal is to make useful AI workflows easy to discover, adapt, and improve—one small contribution at a time.

## Why PromptForge?

- **Modular:** Each prompt lives in its own file.
- **Beginner-friendly:** You can contribute without changing application code.
- **Practical:** Prompts should solve a real, repeatable task.
- **Open:** Contributions from people with different tools, backgrounds, and experience levels are welcome.

## Browse the library

| Category | What you'll find |
|---|---|
| `prompts/coding/` | Code review, debugging, refactoring, tests |
| `prompts/design/` | UI review, accessibility, design handoff |
| `prompts/productivity/` | Planning, documentation, research workflows |
| `prompts/writing/` | Technical writing and editing |

## Add a prompt in 10–15 minutes

1. Find a category under `prompts/`.
2. Copy `prompts/_template.md`.
3. Rename the copy using lowercase kebab-case, e.g. `api-documentation-review.md`.
4. Fill in every section and test the prompt with an AI assistant.
5. Run the validator locally:

   ```bash
   python scripts/validate_prompts.py
   ```

6. Open a pull request using the PR template.

You do not need to edit existing prompts or application code.

## Prompt format

Every prompt must include:

- A clear title
- A short description
- The intended use case
- The prompt itself
- Expected input
- Expected output
- Tags
- A note about limitations when relevant

See [`prompts/_template.md`](prompts/_template.md).

## Quality standards

A good PromptForge contribution is:

- Original or properly licensed
- Specific and actionable
- Safe, respectful, and non-deceptive
- Free of secrets, personal data, and proprietary content
- Tested at least once and honestly described

Do not submit prompt dumps, copied paywalled content, spam, affiliate promotions, or prompts designed to facilitate harm.

## Contributing

Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening a PR. First-time contributors are especially welcome—look for issues labeled `good first issue`.

## Join the community

PromptForge is an open-source project, and contributions from the community are welcome!

 You can help by:

- Adding useful, tested AI prompts
- Improving existing prompts
- Fixing documentation
- Suggesting new prompt categories
- Reviewing contributions

New to open source? Look for issues labeled good first issue in the Issues tab.

Every meaningful contribution helps make PromptForge better for everyone.

Ready to contribute? Choose an issue and submit your first pull request!

## Community

- Issues: report a problem, suggest a prompt, or discuss improvements.
- Discussions: share ideas and ask questions (enable GitHub Discussions in repository settings).
- Pull requests: propose a small, focused improvement.

## License

PromptForge is released under the MIT License. See [`LICENSE`](LICENSE).

## Disclaimer

Prompts are community-contributed starting points. Review outputs before relying on them, especially for security, legal, medical, financial, or other high-impact decisions.
