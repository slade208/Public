## Markdown cheat sheet (GitHub, Obsidian, VS Code, Jupyter)

# Same syntax everywhere. Left side is what you type.
# Examples are indented so they show up raw here.

== Jupyter: only TWO cell types ==
# A notebook is a stack of CELLS. Every cell is one of two types:
#   MARKDOWN cell  -> words. Shift+Enter only DISPLAYS it. Nothing runs.
#   CODE cell      -> runs. Shift+Enter sends it to the kernel (Python).
# One type per cell, no mixing. Explain in a markdown cell,
# then put the code in a code cell right under it.
#
# Cell vs block:
#   CELL  = a box in the notebook (markdown or code)
#   BLOCK = a ``` fenced code block, which is just formatted text
#           INSIDE a markdown cell. It looks like code but never runs.
#
# Pick the type: Esc then M (markdown) or Esc then Y (code),
# or the Code/Markdown dropdown in the toolbar.
# Code cells show [ ]: on the left (becomes [1]: after running).
# Markdown cells have no [ ]: prompt.

== Jupyter: what goes in a CODE cell ==
# Plain Python, no prefix:
  buckets = ["demo", "logs"]
  print(buckets)

# ! = run ONE line as shell:
  !aws s3 ls --endpoint-url https://s3.lab.local

# %%bash = whole cell is shell (must be the very first line):
  %%bash
  for b in demo logs; do
    echo "$b"
  done

# Shell output into a Python variable:
  files = !ls /etc

== Headings ==
  # Title            H1 (Jupyter turns headings into the table of contents)
  ## Section         H2
  ### Subsection     H3 ... down to ###### H6

== Text ==
  **bold**   *italic*   ***bold italic***   ~~strikethrough~~
  `inline code`
  > blockquote / callout
  ---                horizontal rule

== Lists ==
  - bullet
    - nested (indent 2 spaces)
  1. numbered
  - [ ] open task    (GitHub, Obsidian)
  - [x] done task

== Links and images ==
  [link text](https://operations.dev)
  ![alt text](images/diagram.png)

== Code blocks (markdown cell = display only, see CODE cell above to run) ==
  ```bash
  aws s3 ls --endpoint-url https://s3.lab.local
  ```

== Tables ==
  | Bucket | Versioning |
  |--------|------------|
  | demo   | Enabled    |

== Math (Jupyter, Obsidian) ==
  inline   $E = mc^2$
  block    $$\sum_{i=1}^{n} i$$

== Raw HTML (when markdown can't do it) ==
  <span style="color:red">warning</span>

== Gotcha ==
# A single line break does NOT start a new line.
# Leave a blank line between lines to start a new paragraph.

== Jupyter keys (press Esc first) ==
  M / Y              switch cell to Markdown / back to Code
  A / B              insert cell above / below
  Shift+Enter        render markdown or run the cell
  0 0                restart kernel
