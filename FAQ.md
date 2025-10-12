<!-- mtoc-start:5278ffc -->

* [When I run `./foamut` (or `./Alltest`) it says to source an OpenFOAM version!](#when-i-run-foamut-or-alltest-it-says-to-source-an-openfoam-version)
* [What's the difference between `./foamut` and `./Alltest`?](#whats-the-difference-between-foamut-and-alltest)
* [How do I run both serial and parallel tests?](#how-do-i-run-both-serial-and-parallel-tests)
* [Can I run tests without OpenFOAM cases?](#can-i-run-tests-without-openfoam-cases)
* [How do I debug a failing test?](#how-do-i-debug-a-failing-test)

<!-- mtoc-end:5278ffc -->
## When I run `./foamut` (or `./Alltest`) it says to source an OpenFOAM version!

By the time you run `./foamut`, you need to have an OpenFOAM installation sourced.
This can be done by sourcing the `etc/bashrc` file from your installation. There are
[some examples](https://github.com/FoamScience/foamUT/tree/master/.github/workflows)
for popular OpenFOAM forks (yours might be different though, revise your installation
instructions).

## What's the difference between `./foamut` and `./Alltest`?

`./foamut` is the main command (v2.0.0+) built with [bashly](https://bashly.dannyb.co/).
`./Alltest` is a symlink to `./foamut` for backward compatibility. They both execute the same script.

**Key differences from v1.0.0:**
- **Default behavior**: v2.0.0 runs serial tests only (use `--parallel` for parallel tests)
- **New features**: `--standalone`, `--test-driver`, `--test-prefix`, `--report`, `--force-timeout`
- **Catch2 args**: Pass directly without special separators (e.g., `./foamut "[mytag]"`)

## How do I run both serial and parallel tests?

In v2.0.0, you need to run two separate commands:
```bash
# Run serial tests
./foamut

# Run parallel tests
./foamut --parallel
```

Or in CI pipelines:
```bash
# Run all tests (serial + parallel)
./foamut && ./foamut --parallel
```

## Can I run tests without OpenFOAM cases?

Yes! Use the `--standalone` flag:
```bash
./foamut --standalone
```

This runs tests that are:
- Not tagged with any case name (e.g., `[cavity]`)
- Tagged with `[serial]` OR not tagged with `[parallel]`

Perfect for unit tests that don't need mesh or time objects.

## How do I debug a failing test?

Use `--test-prefix` with debugging tools:
```bash
# Debug with gdb
./foamut --test-prefix "gdb --args" "[failing-test]"

# Profile with valgrind
./foamut --test-prefix "valgrind" "[my-test]"

# Use custom profiler
./foamut --test-prefix "perf record" --force-timeout
```

By default, timeout is disabled when using `--test-prefix`. Use `--force-timeout` to keep it.
