# Beluga Copilot Instructions

## Architecture Overview
Beluga is an OCaml-based functional programming language for implementing deductive systems and logics, featuring direct support for higher-order abstract syntax (HOAS) and treating contexts as first-class objects.

**Core Components:**
- `src/core/`: Main type-checking, reconstruction, and operational semantics (library `beluga`)
- `src/syntax/`: LF and Beluga syntax definitions (library `beluga_syntax`)
- `src/parser/`: Lexing and parsing with sedlex (library `beluga_parser`)
- `src/support/`: Utility functions (library `support`)
- `src/harpoon/`: Interactive proof assistant (library and executable `harpoon`)
- `src/beluga/`: Main compiler executable

**Key Data Flows:**
- Source `.bel` files → parser → syntax AST → core type-checker → evaluation/reconstruction
- Harpoon: Interactive mode with tactics, proofs stored in contexts with schemas

**Structural Decisions:**
- Modular OCaml libraries for separation of concerns (parsing, checking, proving)
- HOAS representation uses OCaml functions for binding, enabling direct manipulation
- Contexts as first-class citizens allow meta-level reasoning about object-level contexts

## Developer Workflows

**Setup:**
- `make setup-development`: Creates opam switch with test/doc deps
- `eval $(opam env)`: Activate switch

**Build:**
- `make build`: Compile executables via dune
- `dune exec beluga path/to/file.bel`: Run development beluga
- `dune exec harpoon -- --sig file.bel`: Run development harpoon

**Test:**
- `make test`: Unit tests (ounit2) + integration (TEST.sh)
- `./TEST.sh`: Runs compiler, example, case study, interactive, harpoon tests
- `make coverage`: Generate bisect_ppx coverage reports
- Admissible failures listed in `.admissible-fail`

**Code Quality:**
- `./LINT`: Check trailing whitespace in `.ml`/`.mli` files
- `make fmt`: Auto-format with ocamlformat
- `make doc`: Generate HTML docs

**Debugging:**
- Harpoon interactive mode for step-by-step proofs
- Chatter level in `options.ml` for debug output
- Bisect coverage for test analysis

## Coding Conventions

**Naming (from STYLE):**
- LF terms: `tM`, `tN`; types: `tA`, `tB`; spines: `tS`; heads: `tH`
- Substituted LF: `sA`, `sK`, `sM`
- LF contexts: `cPsi`, `cPhi`
- Contextual objects: `cM` (term), `cT` (type), `cD` (meta-context), `theta` (meta-subst)
- Beluga exprs: `e`, `i`; types: `tau`; contexts: `cD`

**Style:**
- 80 char lines, no tabs, ASCII only
- Tuareg Emacs indentation
- OTBS (One True Brace Style) for sequential code
- Currified functions: `f arg1 arg2`
- Parenthesize tuples: `(x, y)`
- `if` with `then` on test line
- Blank lines between function cases
- `->` at line end

**Modules:**
- `.mli` interfaces for all public modules
- Invariants documented in function comments
- `TODO`/`FIXME` for issues
- Explain OCaml error catches

**Examples:**
- Type declarations: `tp : type. base : tp.`
- HOAS lambda: `lam : (tm → tm) → tm`
- Proof schemas: `schema ctx = some [t:tp] block x : tm, u : oft x t;`

## Integration Points

**Dependencies:**
- OCaml >=4.14, dune 3.7
- Key libs: extlib, gen, linenoise, sedlex, omd, uri
- Test: ounit2, bisect_ppx, ocamlformat

**External Tools:**
- opam for package management
- Emacs beluga-mode (tools/beluga-mode.el)
- rlwrap for improved REPL experience

**File Types:**
- `.bel`: Beluga source files
- `.cfg`: Test configurations
- `.out`: Expected test outputs
- Case studies in `case-studies/`, examples in `examples/`

**CI/CD:**
- GitHub Actions: build-and-test.yml
- Tests run on push/PR with timeouts (10s default)