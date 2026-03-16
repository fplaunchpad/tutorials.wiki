## OCaml and Tooling — Beginner's Guide

A guide that covers the toolchain end-to-end: installing the compiler, managing packages, building projects, wiring up your editor, and keeping your code clean.

---

### What is OCaml?

OCaml is a statically-typed, functional programming language with a native compiler, a powerful module system, algebraic data types, and pattern matching. It compiles to efficient native binaries and has a garbage collector that does not stop the world. It sits in a useful middle ground: expressive enough to write concise high-level code, fast enough for systems and compiler work, and type-safe enough to catch large classes of bugs at compile time.

---

### The Toolchain at a Glance

| Tool               | What it does                                                                                  |
|--------------------|-----------------------------------------------------------------------------------------------|
| `opam`             | Package and compiler-version manager. The entry point for everything.                         |
| `ocamlc`           | Bytecode compiler — compiles to a portable VM format, slow executables but fast to compile.   |
| `ocamlopt`         | Native compiler — compiles to machine code. Fast executables. What you use in production.     |
| `ocaml`            | The bare interactive toplevel (REPL). Rarely used directly.                                   |
| `dune`             | The build system. Invokes `ocamlc`/`ocamlopt` for you — you almost never call those directly. |
| `utop`             | A proper interactive REPL that replaces the bare `ocaml` toplevel.                            |
| `merlin`           | The engine behind all editor intelligence — types, completions, go-to-definition.             |
| `ocaml-lsp-server` | Wraps merlin in the Language Server Protocol so any LSP-aware editor can talk to it.          |
| `ocamlformat`      | Auto-formatter.                                                                               |

---

### `ocamlc` vs `ocamlopt` :: The Two Compilers

OCaml ships with two compilers. They compile the same source code but produce fundamentally different output.

#### `ocamlc` :: The Bytecode Compiler

`ocamlc` compiles `.ml` files into bytecode — a portable, platform-independent instruction set that runs on the OCaml Virtual Machine (`ocamlrun`).

```bash
ocamlc hello.ml -o hello.byte
./hello.byte          # runs via ocamlrun under the hood
```

- **Portable.** The `.byte` binary runs anywhere that has `ocamlrun`, regardless of CPU.
- **Slower at runtime.** Bytecode is interpreted, not executed directly by the CPU.
- **Fast to compile.** No machine-code generation or optimisation pass.
- **Debuggable.** The OCaml debugger (`ocamldebug`) only works with bytecode. You can set breakpoints and step through code.
- **Produces:** `.cmo` (compiled object), `.cma` (archive/library), `.byte` executable.

#### `ocamlopt` :: The Native Compiler

`ocamlopt` compiles `.ml` files directly to native machine code for your CPU.

```bash
ocamlopt hello.ml -o hello
./hello               # runs natively, no VM
```

- **Fast executables.** Typically 3–10x faster than bytecode for CPU-bound work. This is what you ship.
- **Slower to compile.** Runs optimisation passes — inlining, dead-code elimination, unboxing.
- **Not portable.** Output binary is specific to your OS and CPU architecture.
- **No bytecode debugger.** Use `gdb` or `lldb` for native debugging, or rely on LSP inline errors.
- **Produces:** `.cmx` (compiled object), `.cmxa` (archive/library), native executable.

#### Side-by-side

|               | `ocamlc`                     | `ocamlopt`                       |
|---------------|------------------------------|----------------------------------|
| Output        | Bytecode (`.cmo`, `.cma`)    | Machine code (`.cmx`, `.cmxa`)   |
| Runtime speed | Interpreted — slower         | Native — fast                    |
| Compile speed | Fast                         | Slower (runs optimisations)      |
| Portability   | Any platform with `ocamlrun` | CPU/OS specific                  |
| Debugger      | `ocamldebug` works           | Use `gdb` / `lldb`               |
| Use case      | Dev loop, scripting, tools   | Production, performance-critical |

#### In practice :: you never call these directly

`dune build` uses `ocamlopt` by default for executables and switches to `ocamlc` only for bytecode targets you explicitly declare. You interact with dune, not with the compilers directly.

The only times you invoke them manually are one-off experiments or debugging the compiler:

```bash
ocamlopt -O2 -inline 10 foo.ml -o foo    # manual native compile with flags
ocamlc -g foo.ml -o foo.byte             # compile with debug info for ocamldebug
```

#### The intermediate compilation pipeline

Understanding this helps when you read error messages:

```
.ml  source
  │
  ▼
ocamlc / ocamlopt   (type checker + code generator)
  │
  ├── .cmi   ← compiled interface  (type info only, shared by both compilers)
  ├── .cmo   ← bytecode object     (ocamlc only)
  └── .cmx   ← native object       (ocamlopt only)
```

The `.cmi` file is what the compiler reads when you `open` another module — it contains only types and signatures, no code. This is why you see errors like *"compiled interface does not match"* when a `.cmi` was built by a different compiler version or switch. `dune clean` fixes it.

---

### `utop` — The Interactive REPL

The bare `ocaml` toplevel that ships with the compiler is minimal. `utop` is the replacement everyone actually uses.

```bash
opam install utop
utop
```

What `utop` gives you over the bare toplevel:

- Tab completion on module names, values, and types
- Multi-line editing with proper indentation
- Persistent history across sessions
- Inline type display as you type
- Syntax highlighting
- Integration with dune via `dune utop`

#### Basic usage

```ocaml
(* Expressions need ;; to be evaluated *)
let x = 42;;
(* val x : int = 42 *)

(* Load an opam-installed library *)
#require "str";;
#require "yojson";;

(* Load modules from your project after dune build *)
#directory "_build/default/lib";;
#load "my_lib.cma";;
open My_lib;;

(* Check the type of any value *)
List.map;;
(* - : ('a -> 'b) -> 'a list -> 'b list = <fun> *)
```

#### Launch with your project pre-loaded

```bash
dune utop lib     # loads the library in lib/ into utop automatically
dune utop src     # or wherever your library lives
```

The recommended dev loop: `dune build --watch` in one terminal, `dune utop lib` in another. Edit source, dune recompiles, restart utop to pick up the changes.

---

### Merlin — The Intelligence Engine

Merlin is the tool that actually understands your OCaml code at an editor level. It is a persistent process that:

- Tracks the types of every expression in every file
- Resolves module paths and `open` statements
- Finds where a value is defined (go-to-definition)
- Provides completions ranked by type compatibility
- Reports type errors independently of the compiler, giving faster feedback

Every editor feature you think of as "OCaml support" — hover types, error squiggles, jump to definition — is merlin doing the work.

```bash
opam install merlin
```

Merlin does not need you to write `.merlin` config files by hand in modern projects. Dune generates everything merlin needs under `_build/`. The target to know is:

```bash
dune build @check
```

`@check` runs the type checker and produces `.cmi` files — everything merlin reads — but skips native code generation. It is significantly faster than a full `dune build` for large codebases. Run this when you want editor feedback without waiting for a full build.

#### How merlin resolves modules

Merlin needs to know where source files are, where compiled `.cmi` interfaces live, and which preprocessors (`ppx`) are active. It gets all of this from dune's build context. This is why editor intelligence only works after at least one `dune build` or `dune build @check` on a fresh clone — merlin has nothing to read until that first build runs.

---

### How LSP Talks to OCaml — The Full Picture

This is the part that trips up almost everyone configuring a new editor.

#### The chain

```
Your editor (VSCode / Emacs / Neovim)
        │   speaks LSP (JSON-RPC over stdio)
        ▼
ocaml-lsp-server
        │   delegates all real work to
        ▼
merlin  (type inference, completions, definitions)
        │   reads compiled artefacts from
        ▼
_build/ (dune output — .cmi files, ppx-expanded sources)
        │   produced by
        ▼
dune build  /  dune build @check
```

`ocaml-lsp-server` is not a reimplementation of OCaml's type system. It is a thin adapter that translates LSP requests from your editor into merlin queries and sends the results back. All the intelligence is in merlin. All the data merlin reads comes from dune. If any link in this chain is broken, editor support breaks silently.

#### OCaml 5.x and the LSP

OCaml 5 introduced multicore — Domains, Effects, and a new memory model. The compiler internals changed significantly between 4.x and 5.x. Merlin and the LSP must be built against the same compiler version in your switch. You cannot mix a merlin built for OCaml 4.14 with an OCaml 5.2 compiler.

`opam` handles this automatically as long as everything is installed in the **same switch**:

```bash
opam switch create 5.2.0
eval $(opam env)
opam install ocaml-lsp-server merlin    # installs versions built for 5.2.0
```

If you upgrade the OCaml version of a switch, always reinstall the tooling:

```bash
opam upgrade ocaml-lsp-server merlin ocamlformat
```

#### Common breakage scenarios and fixes

| Symptom                                   | Root cause                                           | Fix                                                                                    |
|-------------------------------------------|------------------------------------------------------|----------------------------------------------------------------------------------------|
| No types, no completions in editor        | LSP not running or not found                         | `opam list \| grep lsp` — is it installed in the active switch?                        |
| Everything red in a fresh clone           | `_build/` does not exist yet                         | `dune build @check`                                                                    |
| Types are wrong or stale                  | `_build/` artefacts from a different switch          | `dune clean && dune build @check`                                                      |
| LSP crashes on startup                    | Version mismatch: LSP vs OCaml compiler              | `opam upgrade ocaml-lsp-server merlin`                                                 |
| Go-to-def works but hover types are wrong | Merlin reading wrong `.cmi` files                    | Confirm `opam switch show` matches the project, then `dune clean && dune build @check` |
| `ppx`-generated code shows as errors      | PPX not in the switch                                | `opam install . --deps-only`                                                           |
| Editor works on one machine, not another  | Different switches with different installed versions | Pin versions in `opam.lock` and share it                                               |

---

### `opam` — The Package Manager

`opam` manages OCaml compiler versions and packages. It is the first thing to install and the foundation everything else sits on.

> **Rule one:** Never install OCaml via your system package manager alone. `apt install ocaml`, `brew install ocaml`, and `pacman -S ocaml` all give you a frozen, system-wide OCaml at a fixed version. It will conflict with `opam` and is almost certainly the wrong version for whatever you are building. Install `opam` first, then let `opam` own OCaml.

#### Installing `opam`

```bash
# macOS
brew install opam

# Debian / Ubuntu
sudo apt update && sudo apt install opam

# Arch
sudo pacman -S opam

# Universal installer — always gets the latest opam
bash -sh <(curl -fsSL https://opam.ocaml.org/install.sh)
```

#### Initialising `opam`

```bash
opam init
eval $(opam env)
ocaml --version    # should print the opam-managed version, e.g. 5.2.0
```

`opam init` downloads a base compiler and creates `~/.opam`. When it asks whether to add the shell hook to your `.bashrc` / `.zshrc`, say **yes**. Without the hook, every new terminal tab will silently use the system OCaml instead of opam's.

If you forget or say no, re-run:

```bash
opam init --reinit
```

#### Switches

A **switch** is an isolated environment with its own compiler version and installed packages — similar to a Python virtualenv. You can have many switches and flip between them.

```bash
# Create a global switch with a specific OCaml version
opam switch create 5.2.0

# Create a local switch inside a project directory (recommended)
cd my-project
opam switch create . 5.2.0 --no-install
eval $(opam env)

# List existing switches
opam switch list

# See which switch is currently active
opam switch show
```

After switching, always run `eval $(opam env)` to reload the environment in your current shell.

#### Installing packages

```bash
opam install dune utop ocaml-lsp-server ocamlformat merlin

# Install all dependencies declared in a project's .opam file
opam install . --deps-only

# Search for a package
opam search json

# Update the package index
opam update

# Upgrade installed packages
opam upgrade
```

#### Adding extra repositories

Some packages are not in the default `opam` repository and live in community repos. For example, `qcheck-lin`, `qcheck-stm`, and the multicore testing libraries live in the alpha repo:

```bash
opam repo add alpha git+https://github.com/ocaml/opam-repository-alpha.git
opam update
opam install qcheck-lin qcheck-stm
```

#### Quick opam diagnostics

```bash
# Is the environment loaded?
echo $OCAML_TOPLEVEL_PATH          # should be non-empty

# What compiler is on PATH?
which ocaml && ocaml --version

# Is a package installed in this switch?
opam list | grep <package>
```

---

### `dune` — The Build System

`dune` is the standard build system for OCaml. Every serious OCaml project uses it. You describe your project in plain `dune` files and `dune` figures out dependencies, compilation order, and linking.

#### Installing

```bash
opam install dune
dune --version
```

#### Project layout

A minimal project looks like this:

```
my-project/
├── dune-project          ← project root marker
├── lib/
│   ├── dune              ← build rules for the library
│   └── my_lib.ml
└── bin/
    ├── dune              ← build rules for the executable
    └── main.ml
```

`dune-project`:

```scheme
(lang dune 3.0)
(name my_project)
```

`lib/dune`:

```scheme
(library
 (name my_lib)
 (modules my_lib))
```

`bin/dune`:

```scheme
(executable
 (name main)
 (libraries my_lib))
```

#### Building

```bash
dune build                   # build everything
dune build lib/my_lib.cma    # build a specific target
dune clean                   # delete all build artefacts (use when things break)
```

`dune build` is incremental — it only recompiles what changed.

#### Running executables

```bash
dune exec bin/main.exe           # build and run
dune exec bin/main.exe -- arg1   # pass arguments after --
```

#### `dune test` and `dune runtest`

```bash
dune test                    # run all tests
dune runtest                 # alias for dune test
dune runtest --force         # force re-run even if nothing changed (verbose output)
dune runtest test/           # run tests only under a specific directory
```

Tests in dune are declared in `dune` files:

```scheme
; Inline expect tests (uses ppx_inline_test)
(library
 (name my_lib)
 (inline_tests)
 (preprocess (pps ppx_inline_test)))

; A standalone test executable
(test
 (name test_foo)
 (libraries my_lib alcotest))
```

Run a single test binary directly:

```bash
dune exec test/test_foo.exe
dune exec test/test_foo.exe -- -v    # verbose mode, depends on test framework
```

#### Watching for changes

```bash
dune build --watch     # rebuild automatically on file save
dune test --watch      # re-run tests automatically on file save
```

#### How your IDE sees dune

When you open an OCaml project, your editor's language server (`ocaml-lsp-server`) discovers types, definitions, and errors by reading dune's build output — specifically the compiled interface files (`.cmi`) and the compilation database that dune generates under `_build/`.

**This means the language server only knows about your code after `dune build` has run at least once.** If you open a fresh clone and your editor shows red squiggles on everything, run `dune build` first. The LSP will catch up within a few seconds.

The `_build/` directory is dune's entire workspace. Never edit files inside it — all changes belong in your source tree.

---

### Linting and Formatting

#### `ocamlformat`

`ocamlformat` is the standard auto-formatter. It reformats `.ml` and `.mli` files according to a style configuration.

```bash
opam install ocamlformat
```

Create a `.ocamlformat` file at your project root to configure it:

```ini
version = 0.26.2
profile = default
```

Format a file:

```bash
ocamlformat --inplace lib/my_lib.ml    # reformat in place
ocamlformat --check lib/my_lib.ml      # exit non-zero if file is not formatted (useful in CI)
```

Format everything via dune:

```bash
dune fmt               # reformat all source files
dune fmt --check       # check formatting without changing files
```


### Compiler Warnings

OCaml's compiler has a rich warning system. Warnings are numbered (e.g. Warning 8 is non-exhaustive pattern match). They are not errors by default but you can promote them.

#### Seeing warnings

```bash
dune build 2>&1 | grep Warning
```

Or just look at the output — dune surfaces warnings inline during a build.

#### Treating warnings as errors

In your `dune` file, add a `(flags ...)` stanza:

```scheme
(library
 (name my_lib)
 (ocamlopt_flags (:standard -warn-error +A))   ; all warnings are errors
 (flags (:standard -warn-error +A)))
```

`+A` means "all warnings". Common alternatives:

```
-warn-error +A          ; every warning is an error
-warn-error -8          ; warning 8 (non-exhaustive match) is NOT an error
-warn-error +8+26+27    ; only these three are errors
```

#### Suppressing / ignoring specific warnings

**Globally** in `dune`:

```scheme
(flags (:standard -w -8))          ; silence warning 8 everywhere in this target
(flags (:standard -w -26-27))      ; silence multiple warnings
```

**Locally** in source code with attributes:

```ocaml
(* Suppress a warning for one expression *)
let _ = (some_value [@warning "-8"])

(* Suppress for an entire function *)
let f x =
  match x with
  | Some v -> v
[@@warning "-8"]

(* Suppress for a block of code *)
[@@@warning "-8"]
let partial_match x = match x with Some v -> v
[@@@warning "+8"]    (* re-enable afterwards *)
```

#### Common warnings you will encounter

| Warning | Meaning                      | What to do                                        |
|---------|------------------------------|---------------------------------------------------|
| 8       | Non-exhaustive pattern match | Add the missing case or use `| _ ->` deliberately |
| 26      | Unused module binding        | Remove it or prefix with `_`                      |
| 27      | Unused variable              | Prefix with `_` (e.g. `_unused`)                  |
| 32      | Unused value declaration     | Remove it, or mark `val` as intentionally unused  |
| 33      | Unused `open`                | Remove the `open`                                 |
| 39      | Unused `rec` flag            | Remove `rec` if the function is not recursive     |

---

### Interactive Development with `utop`

`utop` is a significantly better REPL than the bare `ocaml` command. It supports:
- Tab completion for module names and values
- Multi-line editing
- Inline type annotations
- Loading compiled modules from your project

```bash
opam install utop
utop
```

Inside `utop`:

```ocaml
(* Load a library installed via opam *)
#require "str";;
#require "yojson";;

(* Load your project's compiled modules (after dune build) *)
#directory "_build/default/lib";;
#load "my_lib.cma";;
open My_lib;;

(* Check a type *)
let x = Some 42;;
(* val x : int option = Some 42 *)
```

You can also launch `utop` with dune integration so it automatically loads your project:

```bash
dune utop lib    # loads the library in lib/ into a utop session
```

---

### Editor Integration

The recommended setup for any editor is `ocaml-lsp-server`. This gives you:
- Type-at-point (hover to see the type of any expression)
- Go-to-definition
- Find references
- Inline error and warning display
- Auto-completion

```bash
opam install ocaml-lsp-server merlin ocamlformat
```

> ⚠️ The language server must be installed in the **same switch** the project uses. If your project uses switch `5.2.0` but you installed `ocaml-lsp-server` in switch `default`, the editor will either not find it or show type information from the wrong environment. Always verify with `opam switch show`.

#### VSCode

Install the [**OCaml Platform**](https://marketplace.visualstudio.com/items?itemName=ocamllabs.ocaml-platform) extension. It picks up `ocaml-lsp-server` automatically from the active switch. After installing, open the project folder and run `dune build` once, the extension will then show types, errors, and completions. Within the wiki, there is a separeate section for VSCode.

#### Emacs (Doom)

Enable `:lang ocaml` in `init.el`. Doom will use `merlin` for type-at-point and `ocaml-lsp-server` via `lsp-mode`. Format-on-save is handled by `ocamlformat` if the `.ocamlformat` file is present.

#### Neovim

Use `nvim-lspconfig` with the `ocamllsp` server entry:

```lua
require('lspconfig').ocamllsp.setup{}
```

#### How the editor and dune interact

The editor LSP reads from `_build/`. The workflow is:

1. `dune build` (or `dune build --watch` in a background terminal)
2. Editor LSP picks up the compiled output
3. Type information, errors, and completions are live

With `--watch` mode running, the feedback loop is near-instant: save a file, dune recompiles in under a second, the LSP updates.

---

### Useful Resources

#### Learning OCaml

- [**OCaml.org — Tour of OCaml**](https://ocaml.org/docs/tour-of-ocaml) — The fastest hands-on introduction. Start here.
- [**Real World OCaml (free online)**](https://dev.realworldocaml.org/) — The definitive practical book. Chapters 1–4 cover setup, syntax, and the module system.
- [**Cornell CS 3110 — Functional Programming in OCaml**](https://cs3110.github.io/textbook/cover.html) — Excellent for deeply understanding functors, the module system, and proof-based reasoning.
- [**Exercism OCaml Track**](https://exercism.org/tracks/ocaml) — Bite-sized problems with community feedback. Good for building muscle memory.

#### Build System

- [**Dune Documentation**](https://dune.readthedocs.io/en/stable/) — Read *Getting Started* and *Concepts* first.
- [**Dune Quickstart**](https://dune.readthedocs.io/en/stable/quick-start.html) — Minimal working example.

#### Package Manager

- [**opam Manual**](https://opam.ocaml.org/doc/Manual.html) — The Switches and Pinning sections are the most useful.
- [**opam FAQ**](https://opam.ocaml.org/doc/FAQ.html) — Short answers to the most common setup problems.
- [**opam 2.0 Tips**](https://opam.ocaml.org/blog/opam-20-tips/) — Local switches, lock files, `--deps-only`.

#### Standard Library

- [**OCaml Standard Library API**](https://v2.ocaml.org/api/) — `List`, `Array`, `Map`, `Set`, `Hashtbl`, `Printf` are the ones you will open most often.
- [**OCaml Compiler Warning Reference**](https://v2.ocaml.org/manual/comp.html#ss:comp-warnings) — Full numbered list of every compiler warning.

#### Multicore and Concurrent OCaml

- [**Multicore OCaml Wiki**](https://github.com/ocaml-multicore/ocaml-multicore/wiki) — Background on the memory model, `Domain`, and `Atomic`.
- [**`Atomic` module docs**](https://v2.ocaml.org/api/Atomic.html) — Reference for atomic operations.
- [**multicoretests**](https://github.com/ocaml-multicore/multicoretests) — `QCheck-Lin` and `QCheck-STM` for model-based testing of concurrent code.
