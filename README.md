# tree-sitter-zig

[![CI](https://github.com/grammar-grove/tree-sitter-zig/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-zig/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for Zig, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [tree-sitter-grammars/tree-sitter-zig](https://github.com/tree-sitter-grammars/tree-sitter-zig). Upstream changes are
merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

- Zig grammar rules that only reject code, such as mixing operators without parentheses, are not enforced.
- `async` and `await` are still parsed as expressions, although Zig removed them; `usingnamespace` likewise.
- An assignment statement is a `variable_declaration` node; `assignment_expression` appears only where a statement
  has no `;` of its own.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained. The files in `queries/` are partly adapted from
[nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter) under [Apache-2.0](LICENSE-Apache-2.0).
