<p align="center"><a href="README.md">简体中文</a> / English</p>

# XJTLU Academic Report

<p align="center">Produce clean, natural student-style <code>.docx</code> coursework reports for XJTLU—without blue Word theme headings, fake-centered covers, chatbot filler, or cramped tables.</p>

<p align="center"><a href="#quick-start">Quick start</a> · <a href="#four-traps">Four traps it fixes</a> · <a href="#defaults">Defaults &amp; checks</a> · <a href="SKILL.md">SKILL.md</a></p>

Give this Skill to WorkBuddy, Claude Code, Codex, Cursor, Antigravity, or another Skills-compatible AI agent. When drafting, formatting, or reviewing English coursework reports, the agent follows your assignment brief first and defaults to plain XJTLU Word styling that reads like real student work.

<a id="four-traps"></a>

## Four traps it fixes

1. **Default blue Word headings (including linked `* Char` styles)**
   Changing paragraph styles in `python-docx` often leaves headings blue in Word because linked character styles (`Title Char`, `Subtitle Char`, `Heading 1 Char`, `Heading 2 Char`) still carry theme accent colors. This Skill sets both paragraph and linked character styles to black and strips underlines and decorative rules.
2. **Fake vertical centering with blank paragraphs**
   Stacking empty lines breaks as soon as a file opens on another machine. This Skill puts the cover in its own first section with OOXML vertical center alignment and starts the report body in a top-aligned second section.
3. **Chatbot phrasing and inflated conclusions**
   Cuts stock lines like `"This highlights the importance of..."`, `"In conclusion, this problem demonstrates..."`, and `"The algorithm efficiently leverages..."`, strips stray `"Here is..."` prompts and repeated `"Therefore"` openings, and avoids unrequested Abstracts or Conclusions.
4. **Skipping layout and calculation checks before hand-in**
   Requires reopening or parsing the `.docx` to check margins, font size, line spacing, page numbering, and table readability, previewing the cover and dense table pages when visual tools exist, recalculating high-risk tables or sequences, and listing unspecified assumptions (such as BST deletion rules or hashing probe formulas).

<a id="quick-start"></a>

## Quick start

### 1. Install the Skill

Share the [repository link](https://github.com/yaobii-lab/xjtlu-academic-report) with your agent (WorkBuddy, Claude Code, Codex, Cursor, Antigravity, etc.) and ask it to install the Skill and read [SKILL.md](SKILL.md).

Or install via CLI:

```bash
npx skills add yaobii-lab/xjtlu-academic-report -g
```

### 2. Try a prompt

Draft or format a new report:

> Follow this Assignment Brief and turn my lab notes into an XJTLU-formatted Word report (`.docx`) with plain black headings and natural student writing.

Review an existing `.docx`:

> Review this `.docx` coursework report for margins, line spacing, blue headings, cover centering, cramped tables, and chatbot wording, and list any unstated assumptions.

If `doc` (`.docx` editing/rendering) or `humanizer` (prose polishing) is installed in your environment, the agent can pair them naturally; neither is required.

<a id="defaults"></a>

## Defaults and checks

Explicit instructions in the assignment brief always win. When the brief leaves styling unspecified, the Skill uses:

| Area | Default |
| --- | --- |
| File & language | `.docx`, English |
| Page & body | 3 cm margins on all sides; Times New Roman, 11 pt, 1.5 line spacing; simple bottom page numbers |
| Headings & cover | Plain bold black headings without rules; dedicated first section centered horizontally and vertically |
| Tables & code | Simple black/gray borders with readable column widths; 10 pt single-spaced monospace for code/pseudocode |
| Problem sets & algorithms | Mirror problem numbers; method before final answer; separate pseudocode, correctness, and time complexity |

See [SKILL.md](SKILL.md) for the full formatting rules, anti-template checklist, and verification checklist.

Your module's Assignment Brief and university academic regulations always take precedence over the defaults in this Skill.

## License

[MIT](LICENSE) · An unofficial XJTLU project.
