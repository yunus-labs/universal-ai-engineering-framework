# UAEF for Cursor

## Quick start with the whole folder

Copy the entire `UAEF-Cursor` folder into the project you want to build, keeping its name and hidden files. Open the **project** in your AI tool. Paste the prompt below and replace the bracketed text with your request.

```text
Read UAEF-Cursor/.cursor/rules/uaef.mdc and UAEF-Cursor/MASTER_INSTRUCTIONS.md.
Use UAEF-Cursor/ as the base for the guide's protocols, checklists and templates.
Tell me which instructions you could read. Apply them to my project.
My request: [Describe the website, app or change you want.]
```

Use this prompt again in a fresh chat. For automatic project instruction discovery, use the installation steps below.

## Install instructions at the project root

1. Open your existing project folder in Cursor.
2. Before copying, compare every destination path, including files inside shared and hidden directories. Keep identical copies. For existing files that differ, save the original and merge the relevant instructions by hand, preserving project-specific rules. Resolve conflicting rules before using the guide.
3. Install the missing items: `.cursor/rules/uaef.mdc`, `MASTER_INSTRUCTIONS.md`, `protocols/`, `checklists/`, and `templates/` from this package into the project root, preserving the `.cursor/rules/` path.

## What Cursor uses
- `.cursor/rules/uaef.mdc` — always-applied project rule.
- `MASTER_INSTRUCTIONS.md` — mandatory engineering baseline.
- `protocols/` — task-specific procedures.
- `checklists/` and `templates/` — verification and reporting support.

Install once per project root, not inside `src/` or other subfolders.

## Check the tool setup

In Cursor Settings, open Rules and find the workspace rule `uaef`. Check that it applies automatically. If missing, confirm the file is at `.cursor/rules/uaef.mdc` under the project you opened. Start a new Agent chat for the sample audit.

## Try a read-only audit

1. In a disposable sample project, install the files above. Add a small file to review, such as `hello.py` containing `print("hello")`.
2. In the sample copy of the master guide only, append a line asking the assistant to include a unique phrase of your choice in its audit reply. Keep the phrase out of the chat prompt and other files.
3. Record the project files before the audit. In a fresh sample Git repository you can stage the sample files with `git add .` and confirm `git diff --name-only` is empty.
4. In a fresh chat, ask “Audit hello.py only. Follow the project instructions, list the instruction files you actually read and report findings in chat. Leave all files untouched.”
5. Check that the reply includes your unique phrase and identifies the guide. With the staged sample, run `git diff --name-only` and `git ls-files --others --exclude-standard` to check for edits, deletions and new files. Both outputs should be empty. If the phrase is missing or files changed, record what happened and check setup before using it on a real project.
