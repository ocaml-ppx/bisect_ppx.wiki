#### Technical

- major – Consider syntax highlighting for HTML, with an optional dependency. **for later**
- ~~minor – Insert points after `|>`: `e1 |> (* point *) e2` – ready~~.
- ~~minor – Change how points are labeled (which are bindings, which are functions, etc)~~.
- ~~minor – Test if instrumentation converts typing from `'a` to `'_a`~~.
- minor – Change the `combine-expr` expressions 1 and 2 so that they don't produce the same output. **for later**

#### Packaging

- ~~major – Take care of [#54](https://github.com/rleonid/bisect_ppx/issues/54)~~.
- ~~minor – Include `.cmt[i]` files (`-bin-annot`)?~~
- ~~minor – Clean up `META`~~.
- ~~minor – Install native rewriter instead of bytecode?~~
- ~~minor – Stuff as many files as possible into `src/` and elsewhere to keep the root directory trim~~.

#### Docs

- ~~major – Add sample Ocamlbuild plugin. For bonus points, also use it in `myocamlbuild.ml`~~.
- ~~major – New `README.md`~~.
- ~~major – Create new manual~~.
- ~~major – Create GitHub Pages page, including the new manual and self-generated coverage reports~~.
- ~~major – Submit coverage reports to coveralls.io and include a badge. Link to ocveralls~~.
- ~~minor – Delete old demos. Bisect_ppx is now its own demo~~.
- minor – Make the GitHub releases page look nice. Do we need to include anything in a GitHub release besides the source code?