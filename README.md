# Resume Tailoring System

A workflow for creating tailored resumes using Claude Code and [RenderCV](https://docs.rendercv.com/).

## Prerequisites

**Install RenderCV** (requires Python 3.12+):
```bash
pip install "rendercv[full]"
```

## Directory Structure

```
ai/
├── AGENTS.md              # Claude Code instructions
├── weijian_base.yaml      # Master resume (source of truth)
├── README.md
├── vercel/
│   ├── jd.md              # Job description
│   └── resume_vercel.yaml # Generated tailored resume
├── stripe/
│   ├── jd.md
│   └── resume_stripe.yaml
└── ...
```

## Setup
add the following to `.claude/settings.json`
```
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "if [ -f \"$CLAUDE_PROJECT_DIR/AGENTS.md\" ]; then cat \"$CLAUDE_PROJECT_DIR/AGENTS.md\"; fi"
          }
        ]
      }
    ]
  }
}
```

## Workflow

### Create Base resume
```
 rendercv new weijian_base.yml --theme engineeringclassic

 use AI to render existing resume into the yml format
```

### 1. Create a company folder

```bash
mkdir <company_name>
```

### 2. Add the job description

Create `<company_name>/jd.md` with the full job posting:

```bash
# Paste the job description into the file
vi <company_name>/jd.md
```

### 3. Generate tailored resume with Claude Code

Run Claude Code and reference the job description:

```bash
claude
```

Then ask:
```
Tailor my resume for <company_name>/jd.md
```

Claude will:
- Read your base resume (`weijian_base.yaml`)
- Analyze the job description
- Output `<company_name>/resume_<company_name>.yaml`
- Provide a change log and compatibility analysis

### 4. Render to PDF

```bash
rendercv render <company_name>/resume_<company_name>.yaml
```

Output files will be generated in `<company_name>/rendercv_output/`:
- `*.pdf` - Final resume
- `*.html` - HTML version
- `*.md` - Markdown version
- `*.png` - PNG version

## Example

```bash
# Create folder for target company
mkdir anthropic

# Add job description
vi anthropic/jd.md

# Run Claude Code
claude
> Tailor my resume for anthropic/jd.md

# Render the tailored resume
rendercv render anthropic/resume_anthropic.yaml

# View the PDF
open anthropic/rendercv_output/Weijian_Zeng_CV.pdf
```

## Key Files

| File | Purpose |
|------|---------|
| `weijian_base.yaml` | Master resume - all facts, metrics, and experience live here |
| `AGENTS.md` | Instructions for Claude Code - enforces no fabrication policy |
| `<company>/jd.md` | Job description for target role |
| `<company>/resume_<company>.yaml` | Tailored resume output |

## Rules Enforced by AGENTS.md

- No fabricated metrics or numbers
- No assumed skills or technologies
- No inflated titles or scope
- Only rephrasing, reordering, and removing content
- Gaps in qualifications are reported honestly, not papered over

## RenderCV Reference

| Command | Description |
|---------|-------------|
| `rendercv new "Name"` | Create a new template YAML |
| `rendercv render file.yaml` | Render YAML to PDF/HTML/MD/PNG |
| `rendercv --help` | Show all options |

Full documentation: https://docs.rendercv.com/
