## Cursor Cloud specific instructions

### Overview

This is a **content/documentation repository** of Claude AI skill definitions — not a runnable application. Each skill is a self-contained folder under `skills/` with a `SKILL.md` file (YAML frontmatter + markdown instructions), optional scripts, references, and assets. There are no servers, databases, or build systems.

### Validation (lint equivalent)

Run the skill validator against all skills:
```
for skill_dir in skills/*/; do python3 skills/skill-creator/scripts/quick_validate.py "$skill_dir"; done
```

### Creating a new skill

```
python3 skills/skill-creator/scripts/init_skill.py <skill-name> --path skills
```
Note: The generated template uses `[TODO: ...]` for the description field, which YAML interprets as a list. You must replace it with a plain string before the skill will pass validation.

### Packaging a skill

```
python3 skills/skill-creator/scripts/package_skill.py <skill-directory> --output <output-dir>
```

### Python dependencies

Scripts across skills require: `defusedxml`, `lxml`, `openpyxl`, `pillow`, `imageio`, `imageio-ffmpeg`, `pypdf`, `pdfplumber`, `pdf2image`, `numpy`, `pyyaml`. These are installed via pip in the update script. Some skills (e.g., `xlsx`, `docx`, `pptx`) also depend on LibreOffice (`soffice`) as a system CLI tool for document processing, but this is optional and not installed by default.

### Key gotchas

- The `quick_validate.py` script requires `pyyaml` — it is already available in the base system image.
- Individual skills have their own `requirements.txt` (e.g., `skills/mcp-builder/scripts/requirements.txt`, `skills/slack-gif-creator/requirements.txt`) but there is no project-wide dependency manifest.
- The `mcp-builder` and `webapp-testing` skills depend on `anthropic`, `mcp`, and `playwright` respectively — these are heavier dependencies not installed by default. Install them only if working on those specific skills.
- Shell scripts in `skills/web-artifacts-builder/scripts/` expect Node.js to be available for Vite-based project scaffolding.
