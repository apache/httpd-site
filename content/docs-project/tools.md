Title: Tools for Contributors
license: https://www.apache.org/licenses/LICENSE-2.0

# Tools for Contributors

You don't need much to contribute to the Apache HTTP Server
documentation: a text editor and Git will get you started. The right
tools can make the workflow smoother, especially if XML or Git are new
to you.

Everything here is optional. Use whatever works for you.

For building, validating, and previewing the docs, see
[Documentation Format and Build](docsformat.html).

## Text Editors

The documentation is written in XML, so an editor with XML support
makes life easier. Syntax highlighting, auto-closing tags, and
validation feedback help catch mistakes early.

- **VS Code** with the
  [XML extension](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-xml)
  — highlighting, schema validation, and auto-completion. Free and
  cross-platform.
- **Emacs** with `nxml-mode` — built-in XML editing with real-time
  validation against the DTD.
- **Vim** with XML plugins (for example `vim-xml`, `xmledit`) — tag
  matching and completion.
- **Any editor** — the XML format is plain text. If you're comfortable
  in your editor, it will work.

## Version Control Clients

The documentation source is in Git. The build tools are checked out
from Subversion, so you need both clients:

- **Command-line git** (recommended) — what our workflow documentation
  assumes. On macOS, install via Homebrew (`brew install git`) or the
  Xcode command-line tools; on Windows, use
  [Git for Windows](https://gitforwindows.org/).
- **Command-line svn** — needed once per tree, to check out the build
  tools. On macOS, install via Homebrew (`brew install svn`). On
  Windows, use [SlikSVN](https://sliksvn.com/) or
  [TortoiseSVN](https://tortoisesvn.net/).

See the [Git workflow](git.html) for checkout instructions.

## Diff and Merge Tools

For comparing revisions and reviewing changes:

- **git diff** — built into Git. Produces unified diffs on the command
  line.
- **Meld** — visual three-way diff and merge tool. Free,
  cross-platform. Useful for comparing your translation against updated
  English source.
- **vimdiff** — Vim's built-in diff mode.
- **Beyond Compare** — commercial; handles large comparisons.
- **VS Code** — the built-in diff viewer shows two files side by side.

## Regex Testing (for mod_rewrite docs)

If you work on `mod_rewrite` documentation, these tools help verify
that regex examples are correct:

- **[regex101.com](https://regex101.com/)** — interactive regex tester
  with explanation. Select the PCRE2 flavor to match httpd.
- **[RegExr](https://regexr.com/)** — a visual regex tool with a
  reference panel.
- **pcre2test** — command-line PCRE2 testing, for verifying patterns
  exactly as httpd processes them.
- **[grex](https://github.com/pemistahl/grex)** — generates regex
  patterns from example strings, to check that a documented pattern
  matches what you expect.

## AI Assistants

AI coding assistants (GitHub Copilot, Claude, and others) can help with
XML markup if you're not familiar with the format. They generate
boilerplate tags, convert plain text to marked-up XML, and suggest
element structures.

Always review AI-generated markup. These tools can produce XML that
looks right but uses wrong element names or misses project conventions.
When in doubt, check the [style guide](style-guide.html).

## Apache httpd Docs MCP Server

The [Apache httpd docs MCP server](https://github.com/rbowen/apache-httpd-docs-mcp)
lets you query the documentation programmatically: search directives,
look up module details, and browse pages via AI assistants or scripts.
It helps when you look for related documentation or check
cross-references.
