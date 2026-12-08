# ML Course Notes — Maintenance Guidelines

## Scope and language

- These are TUM Machine Learning (IN2064) exam revision notes, not research-paper summaries. Write the notes in English.
- Base each chapter entirely on the corresponding supplied lecture slides. Do not silently add textbook material, new examples, or external assumptions. When a slide contains a possible error, preserve its meaning and explicitly flag the issue rather than silently correcting it.
- Reorganise the lecture by the logic of revision, not by slide-by-slide translation. Keep definitions, assumptions, mathematical reasoning, algorithms, workflows, key comparisons and examples necessary to understand the lecture later.
- Be concise but sufficiently explanatory for final-exam revision. Avoid repeating content, unnecessary introductory prose, and excessive fragmentation. Explain why important formulas and steps work; use the slide notation consistently.
- Keep essential figures and workflows (e.g. train/test flow, taxonomies, decision boundaries, uncertainty plots and task diagrams). Reuse original slide screenshots for hard-to-reproduce graphics; do not screenshot equations, simple tables, or text that can be represented as editable LaTeX or Markdown. Omit purely decorative and redundant visuals. Add a visible numbered English Figure caption; give the source slide number when identifiable.
- Prioritize exam-relevant derivations (e.g. least squares, normal equations, likelihood and MAP, algorithm definitions) and explain the mathematical steps and notation. Keep routine descriptions short. Do not copy lengthy administrative sections, reading lists, or course logistics into the Introduction chapter (retain Sections 1–6 only).

## Repository structure

```text
Notes/
  Introduction/
    Introduction.md
    images/
  [Topic]/
    [Topic].md
    images/
AGENTS.md
README.md
```

- Use one folder per lecture topic, with a descriptive Markdown filename and colocated `images/`. Reuse existing chapters; do not overwrite approved notes unnecessarily.
- Keep the original figures at sufficient resolution, and use relative paths (case-sensitive). For controlled display width, use standalone HTML images with a width attribute (typically 700 px; narrower figures may use 520 px):

```html
<p align="center"><img src="./images/example.png" alt="Descriptive English alt text" width="700"></p>
```

- Prefer local PNG assets. Verify every referenced image exists, opens, and is included in the repository or ZIP. Avoid absolute local paths and transient URLs. Keep the existing README unless specifically asked to edit it.

## Editable mathematics

- Use UTF-8 Markdown. Inline math: `$x_i$`; display math: blank lines before and after a `$$` block. Use editable LaTeX, never screenshots of equations as a substitute for formulas.
- Use explicit braces for superscripts and subscripts; prefer `x^{\ast}` to `x^*`. Use `\mathrm{Var}` rather than unsupported `\operatorname{Var}` when a renderer restricts commands. Keep formula delimiters separate from surrounding emphasis and punctuation.
- Keep matrices and multi-line expressions in display math. Use correct LaTeX row separators `\\` and test the target Markdown renderer for any escaping problems; do not blindly replace syntax. Use renderer-compatible alternatives only if needed.
- Match the original notation, including domain vs. dataset symbols, vector notation, dimensions, and training/test subscripts. Use compact tables where useful, but do not place complex equations in table cells when standalone display math is clearer.

## Quality checks before delivery

- Compare against the actual source PDF and verify key formulas and figure captions. If it is unavailable, state that source fidelity has not been independently checked.
- Check balanced math delimiters, braces, LaTeX commands and relative image links; inspect ZIP contents and extractability. Distinguish static checks from actual rendering in GitHub, Cursor/VS Code, or PyCharm; never claim an unperformed preview.
- Preserve approved content and repository history, review the intended Git diff, and avoid force-pushing or unrelated changes. Confirm GitHub upload only after an authorized push and remote verification.
- Do not redistribute course materials or slide screenshots publicly unless permitted by the relevant rights holders.
