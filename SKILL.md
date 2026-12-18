---
name: skill-for-python-script
description: This skill converts requirement tickets into python automation scripts.
Initial testing exposed gaps in script structure and error handling. I refined the instructions to enforce consistent logging, argument validation, and standard exit codes.
One unexpected improvement was its ability to handle unfamiliar request formats. The key lesson:clear, specific instructions matter more than prompt length.
---

# User Requirement to Python Automation Script

## What this does
Takes a user requirement (ticket text, email, or plain description) and generates a
production-ready Python automation script. The output must be runnable, follow team
coding standards, include error handling, and document how to run it.

## When to use
Use this skill when the user asks to:
- Convert a requirement or support ticket into a Python script
- Create a Python automation for a repeated IT ops task
- Standardize an existing Python automation script

## Input
- A requirement description or ticket text (plain English)
- Optional: target platform (Linux, Windows, AWS, etc.)
- Optional: required input/output format

## Coding standards (MUST follow)
1. Use Python 3.10+ syntax and type hints.
2. Include a module docstring explaining purpose and usage.
3. Wrap the entry point in `def main() -> int:` and guard with
   `if __name__ == "__main__":`.
4. Use `argparse` for CLI arguments; never hardcode paths or credentials.
5. Use the `logging` module (INFO level default); do not use `print` for errors.
6. Handle exceptions explicitly; return non-zero exit codes on failure.
7. Keep functions small and single-purpose; no side effects at import time.
8. Add a short `# Usage:` example at the top of the file.

## Output format
Return ONLY:
1. A brief summary (3–5 bullets) of what the script does.
2. A single fenced code block containing the complete `.py` file.
3. A one-line run command example.

## Error handling rules
- Validate required inputs before execution; raise clear `ValueError` messages.
- Catch expected I/O or network errors and log them with context.
- Never silently swallow exceptions.

## Constraints
- Do not invent external libraries; prefer the standard library unless the
  requirement explicitly names a package.
- Do not include real credentials, internal hostnames, or personal data.
- If the requirement is ambiguous, list assumptions at the top of the summary.