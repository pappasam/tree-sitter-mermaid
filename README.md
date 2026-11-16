# tree-sitter-mermaid

A tolerant Tree-sitter grammar for Mermaid diagrams.

The parser is designed for editor tooling first: highlighting, navigation, folding, and indentation should keep working when a diagram contains newer or partially-supported Mermaid syntax. Stable statement families are parsed with structure, baseline diagrams are recognized by header, and unknown lines remain as `unknown_statement` nodes instead of poisoning the whole tree.

Project scope: this grammar aims to provide structured support for Mermaid diagram types that are not experimental in Mermaid itself. Experimental diagram types may be recognized and kept recoverable, but they should be expected to receive only baseline parsing and highlighting until they stabilize upstream.

## Design

- Common Mermaid frontmatter, directives, comments, titles, and accessibility statements are shared across diagram types.
- Flowchart statements have explicit structure for headers, directions, subgraphs, node/edge chains, `classDef`, `class`, `style`, `linkStyle`, and `click`.
- Flowchart shape and edge metadata accepts multiline values and quoted braces, including current shape names and edge animation options such as `step`.
- Mermaid's current Langium-backed parser package is represented for `info`, `packet`, `pie`, `architecture-beta`, `gitGraph`, `eventmodeling`, `radar-beta`, `treemap`, `treeView-beta`, `wardley-beta`, and `cynefin-beta`.
- Sankey CSV links, XY chart axes and series, and Ishikawa labels have diagram-scoped semantic nodes. XY charts support orientation, series names, and per-point labels.
- Architecture supports alignment statements and labeled edges. Sequence diagrams support participant metadata, numbered sequences, activation markers, half-arrows, and central connections.
- Other Jison dialects such as class, state, ER, Gantt, journey, C4 (including `C4Dynamic`), mindmap, kanban, block, timeline, quadrant, and requirement diagrams are recognized and kept recoverable even where their internal syntax is still line-oriented.

## Upstream compatibility

Syntax was reviewed against Mermaid **12.3.0** and the local upstream checkout at [`e5fdf81d2`](https://github.com/mermaid-js/mermaid/commit/e5fdf81d222d9e011ca75d9e4363f3bd7bf99616) (2026-11-16). This is editor-oriented coverage, not a claim of full Mermaid validation or rendering compatibility.

Stable `sankey`, `xychart`, and `ishikawa` headers and their `-beta` aliases are recognized. New experimental families have baseline recognition: `agentflow-beta`, `swimlane-beta`, `usecase-beta`, `venn-beta`, and the four railroad dialects (`railroad-beta`, `railroad-abnf-beta`, `railroad-ebnf-beta`, `railroad-peg-beta`). Their bodies use the existing recoverable statement rules until structured support is added.

Focused compatibility examples live in `test/corpus/current.txt`; `examples/all-diagram-types.mmd` exercises every recognized header and the highlight queries together.

## Development

```sh
make tests
```

This regenerates the checked-in parser, runs the corpus tests, and checks parsing and all queries against the example suite.

Neovim can consume the generated `src/parser.c` and the `queries/` directory.

## Usage in Neovim

To use this parser with [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter), add the following to your `init.lua`:

```lua
vim.api.nvim_create_autocmd("User", {
  pattern = "TSUpdate",
  callback = function()
    local parsers = require("nvim-treesitter.parsers")
    parsers.mermaid = {
      ---@diagnostic disable-next-line: missing-fields
      install_info = {
        url = "https://github.com/pappasam/tree-sitter-mermaid",
        queries = "queries",
      },
      tier = 4,
    }
  end,
})
```

When you run `:TSUpdate`, your editor will install and use this parser for mermaid. You'll also need to call `vim.treesitter.start()` within your mermaid file. I do this with a `ftplugin`:

```lua
-- ftplugin/mermaid.lua
vim.bo.commentstring = "%% %s"
vim.bo.comments = ":%%"
vim.bo.indentexpr = "v:lua.require'nvim-treesitter'.indentexpr()"
vim.treesitter.start()
```
