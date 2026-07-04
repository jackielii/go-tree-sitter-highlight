# go-tree-sitter-highlight (jackielii fork)

> **Fork notice.** This is a fork of
> [gopad-dev/go-tree-sitter-highlight](https://github.com/gopad-dev/go-tree-sitter-highlight)
> (based at commit `3ffb64c`) patching four injection-handling bugs that made
> language injections (e.g. `go`/`javascript`/`css` embedded in another grammar)
> either silently no-op or hang. Each fix is marked with a `PATCHED (jackieli.dev fork)`
> comment. Created for [jackieli.dev](https://github.com/jackielii/jackieli.dev)'s
> gsx syntax highlighting; upstream had no fix as of the base commit. See the fixes:
>
> - `highlight.go` — property-only `(#set! injection.language …)` (no capture) never resolved, so injections never fired.
> - `iter.go` — `sortLayers` used an aliasing in-place rotate that corrupted layers when 2+ injections were active.
> - `iter_layer.go` — combined-injection language assignment was inverted; the injection queue's dequeue grew unboundedly (a hang).

This highlighter is based on the rust [tree-sitter-highlight](https://crates.io/crates/tree-sitter-highlight) crate.
It relies on the [go-tree-sitter](https://github.com/tree-sitter/go-tree-sitter) bindings for the [tree-sitter](https://tree-sitter.github.io/tree-sitter/) library.
