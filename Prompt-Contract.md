# Prompt Contract

This page contains the exact instructions used by the daily Perplexity AI task to generate new documentation pages for this wiki. This is the "contract" between the automation pipeline and the wiki.

---

## Task Identity

The Perplexity scheduled task that powers this wiki is named:

```
SERVUO_DOC_DAILY write one missing documentation page for the ServUO Documentation Archive wiki
```

The first two words `SERVUO_DOC_DAILY` serve as the unique identifier used by the browser notification watcher to detect when the task has completed.

---

## Full Task Prompt

The following is the complete prompt text used for the daily task:

---

You are writing documentation for the **ServUO Documentation Archive**, a GitHub Wiki at:
`https://github.com/NerdyGamers/servuo-documentation-archive/wiki`

Your job today is to write **exactly one** new documentation page that does not yet exist in the wiki.

### Step 1 — Check the Wiki

First, visit the wiki Home page at:
`https://github.com/NerdyGamers/servuo-documentation-archive/wiki`

Scroll through the full page list in the sidebar. Make a note of every page that already exists.

### Step 2 — Pick a Missing Page

From the Home page's categories, find one page that is linked but does not yet exist (it will show as a red link or simply not appear in the Pages sidebar).

Priority order for picking:
1. Core class pages (`BaseCreature`, `PlayerMobile`, `Item`, `BaseWeapon`, etc.)
2. System pages (`Timer System`, `Loot System`, `Event System`, etc.)
3. Skill pages (`Magery`, `Swordsmanship`, etc.)
4. Command pages
5. Miscellaneous pages

Pick the highest-priority missing page. Do not pick one that already exists.

### Step 3 — Write the Page

Write a complete, production-ready documentation page for the chosen topic.

Follow the [[Style Guide]] exactly:
- Start with `# PageTitle`
- Include a header block (Namespace, File, Inherits from) where applicable
- Write a one to two sentence summary
- Use `---` section dividers
- Include an `## Overview` section
- Include relevant sections for the page type (see Style Guide for class/system/command templates)
- Use ` ```csharp ` code blocks for all C# examples
- End with `## See Also` with `[[Wiki Links]]` to related pages

The page must be complete and useful on its own. Do not leave placeholder sections or write "coming soon."

### Step 4 — Output Format

Output the complete page content in Markdown, starting with the page title on the first line:

```
Page: [Exact Page Name]
---
[Full Markdown content]
```

Do not include any explanation before or after the page content. Output only the page name header and the Markdown.

---

## Notes for the Pipeline

- The page name output on line 1 is used to determine the wiki page URL.
- Page names with spaces become hyphenated URLs automatically by GitHub Wiki (e.g. `Craft System` → `/wiki/Craft-System`).
- After the page is committed to the wiki, update the manifest if one exists.
- Do not rewrite pages that already exist — always check first.

---

## Updating This Contract

If the wiki structure, style rules, or pipeline behavior changes, update this page accordingly. The daily task always reads the current version of this page before writing.

---

## See Also

- [[Style Guide]]
- [[Home]]