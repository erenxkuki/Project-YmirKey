# Kingmor Protection

A source-level Lua obfuscator that compiles Lua to a custom bytecode ("tape")
and embeds a randomized, string-mangled Kingmor-VM interpreter in the output.
The protected script runs on any Lua 5.1-style host (`load`) with no
dependencies.

## How it works

1. **Parse** - a Lua/Luau parser (`kmp/lang.py`) turns source into an AST,
   including `goto`/labels, methods, varargs, metatables and table
   constructors.
2. **Compile** - `kmp/codegen.py` compiles the AST to register bytecode:
   functions become protos with params, upvals and per-proto constants;
   closures capture locals as boxed cells.
3. **Serialize** - `kmp/serialize.py` packs every proto into a binary tape.
4. **Protect** - `kmp/protect.py` emits a fresh interpreter per build:
   - per-build opcode remap (ops are shuffled every build)
   - per-build encryption keys for the tape and every string constant
   - randomized `_km_*` helper names
   - fingerprint probes that detect tampering with the interpreter
   - junk protos and control-flow noise between real handlers
5. **Run** - the embedded `_km_run` deserializes and executes the tape in the
   target's Lua VM.

## Usage

```bash
python3 cli.py myscript.lua -o myscript.protected.lua
# or from Python:
from kmp.protect import protect
out = protect("print('hello')")
```

## Tests

```bash
python3 tests/test_core.py      # 18 core semantics tests
python3 tests/test_stress.py    # 20 stress tests (stdlib, closures, goto, ...)
```

38 tests pass end-to-end: protect -> `load` -> run -> compare output against
the expected result.

## Notes

- Protected output is Lua 5.1-load compatible (works under lupa, Roblox
  Luau-style hosts with a 5.1-compatible `load`).
- `goto` support covers labels and forward/backward jumps within a function.
