---
name: xjtlu-academic-report
description: "Use when creating, editing, formatting, or reviewing XJTLU coursework reports, especially Word docx submissions. Produces formal but natural academic reports: compliant formatting, readable structure, black headings, no default Word theme look, no AI template tone, and no over-polished chatbot wording."
creator: "Yaobii (github: yaobii-lab)"
license: MIT
---

# XJTLU academic report

Use this skill for XJTLU coursework reports, assignment solutions, lab reports, and Word submissions. If installed, it pairs naturally with `humanizer` when existing text needs to sound less AI-written, and with `doc` when generating or editing `.docx` files—neither is required.

## Goal

Make the report look like a serious student submission:

- **规范**：follows the assignment's explicit format first.
- **可读**：clear hierarchy, enough spacing, no cramped tables.
- **无 AI 味**：no chatbot phrasing, no inflated significance, no generic conclusions.
- **无模板感**：avoid blue Word theme headings, decorative lines, over-designed covers, and stock document styling.

## Priority order

1. Follow the assignment brief exactly.
2. Preserve correctness of answers and calculations.
3. Use a plain academic Word style.
4. Make the writing natural and concise.
5. Only add decoration if the assignment asks for it.

## Default XJTLU Word style

Unless the brief says otherwise:

- File type: `.docx`, not PDF.
- Language: English.
- Margins: 3 cm on all sides.
- Font: follow the brief first. If the brief gives no strict font or lists several acceptable fonts, prefer Times New Roman for academic reports.
- Body size: 11 pt.
- Line spacing: 1.5.
- Page numbers: centered footer or simple bottom footer.
- Headings: black, bold, plain. No blue, no theme accent color, no underline, no decorative horizontal rule.
- Cover: simple title block, horizontally and vertically centered on the page. Title bold. No colored title, no Word theme line, no icons, no large empty branding treatment.
- Tables: use only when they improve clarity. Keep borders simple and black/gray. Avoid narrow columns that wrap every word.
- Code/pseudocode: monospace 10 pt, single line spacing, modest left indent.
- Trees/diagrams: use clear monospace drawings or inserted images. Do not use decorative shapes unless needed for legibility.

When using `python-docx`, explicitly set both paragraph styles and linked character styles:

- `Title`
- `Title Char`
- `Subtitle`
- `Subtitle Char`
- `Heading 1`
- `Heading 1 Char`
- `Heading 2`
- `Heading 2 Char`

Set all of them to black. Word may keep blue linked character styles even after paragraph headings are changed.

For a centered cover page, make the cover its own first section and set section vertical alignment to center in OOXML. Start the report body in a new section with top alignment. Do not fake vertical centering by adding many blank paragraphs.

## Writing style

Write like a capable student explaining the work, not like a brochure or chatbot.

Prefer:

- "I use the inorder successor rule."
- "This cannot happen because V is above X on the stack."
- "The table has 12 items, so the load factor is 12 / 19."

Avoid:

- "This highlights the importance of..."
- "This serves as a crucial example of..."
- "In conclusion, this problem demonstrates..."
- "Additionally, it is important to note that..."
- "The algorithm efficiently leverages..."

Use `Final answer:` only when it helps marking. It is acceptable in algorithm/math assignments, but keep it plain, not bold-heavy across every sentence.

## Structure

For problem-set reports:

1. Mirror the problem numbers.
2. For each problem, give the method before the final answer when reasoning matters.
3. Put long intermediate work in compact tables or monospace blocks.
4. Do not add abstract, introduction, conclusion, or references unless required.
5. Do not write filler paragraphs to make the report look longer.

For algorithm questions:

- State the algorithm.
- Give pseudocode if asked.
- Explain correctness in direct terms.
- Explain time complexity separately.
- Do not write full program code when the brief asks for pseudocode.

## Anti-template checklist

Before delivery, check:

- No blue headings remain.
- No Word default cover line remains.
- Cover title block is centered on the page, not stuck near the top.
- No title-case marketing headings unless copied from the assignment.
- No emoji or decorative symbols.
- No "Here is...", "I hope this helps", "would you like me to..." inside the report.
- No broad, fake-significance sentences.
- No repeated "Therefore" at the start of every conclusion.
- No tables that are technically correct but hard to read.
- No unexplained assumptions hidden in the answer.

## Verification checklist

Before saying the report is ready:

1. Reopen or parse the `.docx` and confirm the required text is present.
2. Check margins, font size, line spacing, page numbering, and table count.
3. If visual tools are available, render or preview at least the first page and any dense table pages.
4. If visual rendering is not available, say so and ask the user to do a final Word preview.
5. For math/data-structure answers, independently recalculate high-risk tables or sequences.
6. List any assumptions that the assignment did not specify, such as BST deletion rule or probing formula.
