# revorter — Offline Edition (`news-reporter-offline`)

A **100% offline, self-contained** companion skill to `news-reporter` for
drafting, editing, pitching, and fact-checking news strictly from
**user-provided notes, transcripts, documents, and local files** — with zero
web search, zero internet access, and zero external API calls.

## Online vs. Offline Edition

| Feature | Online (`SKILL.md` at repo root) | Offline (`offline/SKILL.md`) |
| :--- | :--- | :--- |
| Internet / web search | Uses web tools when available | **Never** — strictly local/pasted sources |
| Source citation | Outlet name, date, and URL | Short source tags (`[S1]`, `[S2]`, filename/page/line) |
| Background context | Can look up & corroborate online | Only from supplied sources; gaps marked `[VERIFY: ...]` |
| Contradiction check | Cross-checks external outlets | Audits discrepancies across provided files |
| Standalone folder | Repo root | Self-contained `offline/` folder |

## How it works

1. **Inventory sources** — assigns `[S1]`, `[S2]`, ... tags to every file,
   transcript, note, or press release you supply.
2. **Scope the assignment** — confirms format, length, tone, and style (AP by
   default).
3. **Extract & cross-check locally** — verifies names, dates, quotes, and math
   across your documents and logs contradictions.
4. **Draft inverted-pyramid copy** — answers 5W1H strictly from supplied facts,
   using exact verbatim quotes and inline `[S#]` tags.
5. **Audit every sentence** — removes assumptions and outside-memory fill-ins.
6. **Report gaps** — ends with **Sources Used**, **Contradictions Found**, and
   **Missing / Needs Verification**.

## Repository layout

```text
offline/
├── README.md                            # This file
├── SKILL.md                             # Offline entrypoint (name: news-reporter-offline)
└── references/
    ├── story-templates.md               # Offline templates using [S#] citations
    └── ethics-and-verification.md       # Offline checklist, contradiction log, legal flags
```

## Installation

Copy the `offline/` folder and rename it to `news-reporter-offline` so it can
live alongside the online skill without naming conflicts.

**Global (all workspaces) — Windows PowerShell:**
```powershell
Copy-Item -Recurse -Force .\offline `
  "$HOME\.gemini\config\skills\news-reporter-offline"
```

**Global — macOS/Linux:**
```bash
mkdir -p ~/.gemini/config/skills
cp -R offline ~/.gemini/config/skills/news-reporter-offline
```

**Workspace-only (single project):**
Copy `offline/` to `<your-project>/.agents/skills/news-reporter-offline`.

## Usage

Attach or paste your source material, then ask naturally:

- "Using only the attached interview transcript and PDF, write a 350-word hard-news story."
- "Turn this pasted press release into a balanced news brief and list every claim needing independent confirmation."
- "Fact-check this draft article strictly against these three local memos."
- "Prepare interview questions from these notes without assuming anything not in the text."

## Disclaimers

- **Offline means closed-world:** The skill cannot verify whether supplied
  documents are authentic, current, or complete. It only checks internal
  consistency against what you provide.
- **AI error risk:** Large language models can still misread numbers, mix up
  speakers, or slip outside facts into prose. Always review inline `[S#]`
  citations and verify claims against primary evidence before publishing.
- **Not legal or editorial advice:** Does not replace an editor, fact-checker,
  or legal counsel. Responsibility for published content remains with the human
  publisher.
- **No affiliation:** Independent skill; "AP style" is referenced solely as a
  writing convention. Provided as-is under the repository's MIT License.
