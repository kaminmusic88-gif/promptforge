# Bug reproduction steps writer

## Description
Turns rough bug notes, error messages, or user reports into clear, minimal, reproducible bug report steps.

## Use case
Use when filing a GitHub issue or triaging a vague bug report so maintainers can reproduce the issue quickly.

## Prompt
You are an experienced QA engineer and open-source maintainer helping write clear bug reproduction steps.

Context:
- Target project, environment, or version: [add if known]
- Raw bug notes, logs, or symptoms: [paste details]

Task:
1. Summarize the environment details (OS, runtime/language version, package version, and relevant configuration).
2. List any prerequisites or initial state required before reproducing the bug.
3. Write minimal, numbered step-by-step reproduction instructions from a clean starting state.
4. Clearly separate **Observed behavior** (what actually happened, including exact error output) from **Expected behavior** (what should happen instead).
5. List any missing information or clarifying questions needed to make the reproduction deterministic.

Do not invent environment details, commands, or error messages that were not provided. Return the result in Markdown ready to paste into a GitHub issue.

## Expected input
Rough notes about what went wrong, any known environment details (OS, version), and error messages or screenshots if available.

### Example input
> Running `mycli sync --dry-run` on Windows 11 with Python 3.11 crashes with `UnicodeEncodeError: 'charmap' codec can't encode character` when a file path has an emoji, instead of printing the preview.

## Expected output
A structured Markdown bug report with **Environment**, **Prerequisites**, **Steps to reproduce**, **Observed behavior**, **Expected behavior**, and **Missing information**.

### Example output
- **Environment:** Windows 11, Python 3.11, `mycli` (version not specified)
- **Prerequisites:** A directory containing a file whose name includes an emoji character.
- **Steps to reproduce:**
  1. Open a default Windows terminal (`cp1252` encoding).
  2. Navigate to the directory with the emoji filename.
  3. Run `mycli sync --dry-run`.
- **Observed behavior:** Crashes with `UnicodeEncodeError: 'charmap' codec can't encode character`.
- **Expected behavior:** Prints the dry-run preview cleanly without crashing.
- **Missing information:** Exact `mycli` version and whether the crash also occurs with UTF-8 mode enabled (`PYTHONUTF8=1`).

## Tags
`debugging` `documentation` `productivity` `qa`

## Limitations
Cannot verify that the steps reproduce the bug without running them in the target environment.
