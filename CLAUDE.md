# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this is

A minimal C# console application that demonstrates a **left rotation of an
integer array**. The entire program is a single algorithm plus a `Main`
driver that rotates a hardcoded sample array and prints the result. There is
no library, service, test project, or external dependency — treat this as a
small algorithm/exercise repo, not a production system.

The `vailsys` name comes from the project scaffold; the meaningful code lives
in `RotateLeftArray.cs`.

## Repository layout

```
RotateLeftArray/
├── CLAUDE.md                         # This file
└── vailsys/
    ├── vailsys.sln                   # Visual Studio solution (single project)
    ├── 2023-11-10_11-25-*.png        # Screenshots of the code in Visual Studio
    └── vailsys/
        ├── vailsys.csproj            # .NET 6 console project (OutputType Exe)
        ├── RotateLeftArray.cs        # The only source file — all logic lives here
        ├── bin/                      # Committed build output (see "Housekeeping")
        └── obj/                      # Committed build intermediates (see "Housekeeping")
```

The only file you normally edit is
`vailsys/vailsys/RotateLeftArray.cs`.

## The code

`RotateLeftArray.cs` defines a single `public class RotateArray` with two
static methods:

- `Main()` — builds `{1,2,3,4,5,6,7}`, calls `RotateLeft(array, 2)`, and
  writes the result space-separated to stdout. Expected output: `3 4 5 6 7 1 2`.
- `RotateLeft(int[] array, int positions)` — returns a **new** array rotated
  left by `positions`. It:
  - throws `ArgumentOutOfRangeException` when `positions < 0`,
  - reduces `positions` modulo the array length to handle over-rotation,
  - places each element at `(i + n - positions) % n` in the result.

The function does not mutate the input array; it allocates and returns a new
one.

### Known edge cases / gotchas

- **Empty array:** `positions % n` divides by zero when `array.Length == 0`,
  throwing `DivideByZeroException`. There is no guard for this. If you add
  behavior, decide explicitly (return empty vs. throw) and keep it consistent.
- **Naming:** despite the `positions % n` and index math, verify direction by
  the sample: input `{1..7}` rotated by 2 yields `{3,4,5,6,7,1,2}` — a genuine
  **left** rotation. Preserve this behavior if you refactor.
- The project has `Nullable` and `ImplicitUsings` enabled (`vailsys.csproj`),
  so nullable-reference warnings are on and common `System.*` usings are
  implicit. The source still declares `using System;` explicitly — harmless.

## Build & run

Target framework is **.NET 6** (`net6.0`). From the `vailsys/` directory (the
one containing the `.sln`):

```bash
cd vailsys
dotnet build                          # builds the solution
dotnet run --project vailsys          # builds and runs; prints: 3 4 5 6 7 1 2
```

Or open `vailsys/vailsys.sln` in Visual Studio and run the `vailsys` project
(this is how the committed screenshots were produced).

There is no test suite. To verify a change, run the program and confirm the
printed output, or temporarily edit the sample input in `Main` to exercise the
case you care about (then revert).

## Conventions

- **Language/style:** idiomatic C#; the existing code uses explicit,
  step-by-step comments describing each block. Match that commenting density
  and the existing brace-on-next-line (Allman) style if you extend it.
- **Immutability:** `RotateLeft` returns a new array rather than mutating in
  place — keep that contract if you modify it.
- **Validation:** input validation is done with guard clauses that throw
  standard framework exceptions (`ArgumentOutOfRangeException`). Follow the
  same pattern for any new validation.
- Keep everything in the single `RotateArray` class unless a change genuinely
  warrants new files; this repo's value is its simplicity.

## Housekeeping notes

- `bin/` and `obj/` build artifacts are **committed** to the repo and there is
  **no `.gitignore`**. Avoid committing further build output. If you build
  locally, do not stage the regenerated `bin/`/`obj/` churn unless the task is
  specifically about build configuration. Consider adding a `.gitignore` for
  `bin/`/`obj/` only if asked.
- The two `.png` files are Visual Studio screenshots of the source, kept for
  reference; they are not part of the build.

## Git workflow

- Development branch for AI-assisted changes: `claude/claude-md-documentation-ilokmy`
  (create locally from the latest default branch if it does not exist).
- Default branch is `main`.
- Commit with clear, descriptive messages and push with
  `git push -u origin <branch-name>`.
- Do **not** open a pull request unless explicitly asked.
