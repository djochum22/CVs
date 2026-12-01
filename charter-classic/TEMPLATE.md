# Template: charter-classic

- **Type:** CV
- **Source extension:** .tex
- **Engine/toolchain:** pdflatex
- **Page limit:** 2 page(s)
- **Fonts:** Charter (system font via the psnfss `charter` package - ships with standard TeX distributions, no install needed)
- **Class/packages:** article (a4paper, 11pt); charter, titlesec, enumitem, hyperref, needspace, xcolor, geometry, tabularx - all standard

## Compile command

    cd cv && rm -f <file>.pdf && mkdir -p build && pdflatex -interaction=nonstopmode -output-directory=build <file>.tex && mv build/<file>.pdf ./

## Style rules

- Single column; centered header with the name in bold small caps, then address and a contact line (phone | email | LinkedIn | GitHub) with the email as literal text
- Section headings are small caps with a full-width rule; section order: Technical Skills, Education, Projects, Courses (optional), Work Experience, Languages
- Entries use `\resumeSubheading{title}{dates}{subtitle}{location}`: bold title left, dates right, italic subtitle and location below; project headings use `\resumeProject{name}{tech stack}`
- Bullets are round (`\textbullet`), set in `\small`; dates in the form "October 2024 -- Present"
- Keep bullets to 1-2 lines; do not place `\vspace` between `\item` entries
- No Profile/summary section: positioning belongs in the cover letter
- Every Work Experience and Projects bullet uses the XYZ formula: "Accomplished [X], as measured by [Y], by doing [Z]" with real metrics only
- Drop optional sections (Courses) rather than leaving them empty

## Known pitfalls

- Pass an empty tech-stack argument as `{}` to `\resumeProject`; the macro then omits the "|" separator
- Escape `&`, `%`, `#` and `_` in content; write `\ss{}` or the literal "ss"/"ß" with `utf8` input (inputenc is loaded)
- `\resumeSubheading` includes `\needspace` to keep a title from being orphaned at a page bottom; if a section still breaks badly, add `\newpage` before the section
- Compiled with pdflatex: the text layer is T1-encoded, so accented characters extract correctly for ATS
