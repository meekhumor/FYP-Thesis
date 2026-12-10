LaTeX version of "Autonomous Navigation Using a Forked Mobile Robot"

Project Structure
  main.tex                 - Root document assembling frontmatter, chapters, references, and appendices
  preamble.tex             - Packages, page geometry, fonts, headings, and TOC/list styling
  frontmatter/             - Title page, certificates, statement, acknowledgements, abstract, abbreviations
  chapters/                - Chapters 1 to 5 (ch1_introduction.tex .. ch5_conclusion.tex)
  references/              - Bibliography (references.tex)
  appendices/              - Appendices A to G (app_a_pin_map.tex .. app_g_dashboard_missions.tex)
  figures/                 - All 25 images (23 figures)
  main.pdf                 - Compiled output (recompile after edits)

Compile (run pdflatex three times so the contents, lists, and citations settle):
  pdflatex main.tex
  pdflatex main.tex
  pdflatex main.tex

Works on Overleaf as is (compiler: pdfLaTeX, main document: main.tex). Equations are numbered per chapter automatically.
