## Markdown cheat sheet (GitHub, Obsidian, VS Code, Jupyter)

# Same syntax everywhere. Left side is what you type.
# Examples are indented so they show up raw here.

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

== Code blocks (display only, they do not run) ==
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
