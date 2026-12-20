# Satori

A statically typed scripting language for recreational engineers who build from scratch. Written in C99: lexer,
parser, typechecker, bytecode compiler and stack VM, about 4k lines.

**Status:** alpha · v0.1.0 · checked 2026-12-20
Works: modules with native C bindings, `let` with type inference, assignment, arithmetic and comparisons with
correct precedence, parentheses, booleans, `if/then/else`, `while` and `loop` with `{}` blocks, `break` and
`continue`, `{}` format strings, Rust-style error messages. Doesn't yet: functions, structs, arrays, `and`/`or`,
and the typechecker doesn't reject type errors (`let x := 1 + "a"` runs and prints `1`).

## Build

Needs a C99 compiler (GCC or Clang), GNU make and a POSIX system.

```sh
make                     # -> bin/satori
make debug               # with symbols, for gdb
sudo make install        # -> /usr/local/bin/satori
```

## Run

```sh
./bin/satori examples/hello.sat
./bin/satori -t file.sat     # token stream
./bin/satori -a file.sat     # AST dump
```

```satori
import io

let score := 85
let name := "Alice"
let i := 0

while i < 3 then {
    i = i + 1
}

if score >= 80 then
    io.println "{}: B, after {} laps", name, i
else
    io.println "{}: keep going", name
```

```text
Alice: B, after 3 laps
```

## Examples

11 of the 20 programs in `examples/` run today: `hello`, `calculator`, `fizzbuzz`, `grading`, `healthcheck`,
`install`, `number_classifier`, `pomodoro_api`, `showcase`, `simple_demo`, `speedtest-cli`.

The other 9 (`concurrency`, `control_flow`, `error_handling`, `file_io`, `functions`, `physics`,
`simple_server`, `structs`, `variables`) are written in syntax the parser doesn't accept yet. They show where
the language is going, and so does `tests/aspirational/`.

## How it works

```text
source -> lexer -> parser -> AST -> typechecker -> codegen -> bytecode -> VM
```

```text
src/core/       values, objects, memory, hash table, source buffers
src/frontend/   lexer, parser, AST, typechecker
src/backend/    AST -> bytecode
src/runtime/    VM and module loader
src/stdlib/     native modules compiled in today: io, string
src/error/      diagnostics with source lines
stdlib/         more native modules (json, net, os, yaml, ...), not wired into the build yet
docs/           language spec, stdlib, internals
```

Design notes: [`ARCHITECTURE.md`](ARCHITECTURE.md), [`docs/spec.md`](docs/spec.md),
[`docs/internals.md`](docs/internals.md), roadmap in [`notes/TODO.md`](notes/TODO.md).

## Philosophy

- Explicit over implicit: know what the machine does.
- Minimal ceremony: write less, express more.
- Zero magic: no hidden runtime costs.
- Build for yourself: your infra, your rules, your wheel to reinvent.

## Limitations

- No functions, structs or arrays; most real programs need them.
- The typechecker exists but doesn't stop ill-typed programs yet.
- `import string` fails to parse (`string` is taken as a keyword); only `io` is usable from scripts.
- No `make test`. The C unit tests in `tests/` (`test_lexer.c`, `test_parser.c`, `test_vm.c`, ...) aren't wired
  into the Makefile.

## License

[MIT](LICENSE).
