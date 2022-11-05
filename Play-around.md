# Things to play around with

As a user of the framework, you have complete freedom in altering its behavior. This document describes some
common ways to do so.

## The Alltest script

### Getting around compilation problems when attempting to compile with multiple OpenFOAM versions

To be able to compile your code with all OpenFOAM forks, all versions need to have the libraries you're linking
the test driver to. This is not the case; because, at least, Foam-Extend doesn't have a `libPstream.so`. Its
parallel functionality is still in `libfoam.so`.

The solution to this to have a list of vital libraries which we check for their existence. If there is no such
library file, we create a dummy one and remove at when finish all the tests. This is translated into
`dummyLibChecks` bash variable near the start of the `Alltest` script.

This is a decent solution; because without that dummy file, you wouldn't be able to compile your tests. But
it should never be actually loaded. If it gets accidentally loaded, the compiler will complain that it's too short.

### Where to run the OpenFOAM cases

The test OpenFOAM cases are actually run off-tree, to minimize interaction between test cases.
A case gets copied to `/dev/shm` by default (that's a path on your RAM, not on your hard disk).
If you want to change this behavior, change the `caseRun` variable near the start of `Alltest` to some other part.

### Set a TimeOut for tests

In CI environments, timing-out commands that might hang is crucial. `Alltest` makes sure your processes get killed
even if they get into some sort of an infinite loop, or just hang for whatever reason.

The default timeout is 15 secs, and you can change it by simply set the `CATCH_TIMEOUT` environment variable.

## The proposed test driver

The [example test driver](https://github.com/FoamScience/foamUT/blob/master/tests/testDriver.C) is written in a way
that works with any OpenFOAM work, simply by letting the fork handle the OpenFOAM initialization parts on its own.

The idea is to split options passed to Catch and options passed to the OpenFOAM side with a `---`:
```bash
/path/to/testDriver [Catch2_params] --- [OpenFOAM_params]
# Example: run the driver on the cavity case in parallel
# -s is passed to catch to make it show details on successful tests too
mpirun -np 4 ./testDriver -s --- -case /dev/shm/cavity -parallel
```

You don't have to stick to this design; you can always ship your own test driver with your tests
and replace this file when needed.

Another thing the proposed test driver does is it instructs `FoamFatal` to **throw exceptions**
so Catch2 can trap them and continue execution of other test cases even if one fails. The effect
of this setting is that you won't see the "Foam FATAL ERROR" messages  on the console anymore.

To reverse this effect, you can add `FatalError.dontThrowExceptions();` at the start of the failing test
to see the full error message as you normally do with solvers.

## Integration with text editors

Catch2 already has most of the functionality required to integrate with most text editors and IDEs. Mainly,
the output from XML reporters is structured in a simple straightforward way which makes it easy to convert
those reports to JSON, a format most text editors understand.

For this end, there is a [Alltest.oneFile script](https://github.com/FoamScience/foamUT/blob/master/Alltest.oneFile)
which executes tests only mentioned in a single file you pass to the script. The report is consolidated into
`reports/<libName>.xml` which can be fed to `xq` (a utility to convert XML to JSON and treat in a `jq` style).

> This script currently compiles all test files in the library your chosen file belongs to. For maximum efficiency,
> it would be better if it compiles only the chosen test file.

A sample of what can be done by integrating **foamUT** tests with [Neovim](https://github.com/neovim/neovim) for
example is shown bellow (This can be done in approx. 150 lines of Lua code):


<p align="center">
<img src="https://user-images.githubusercontent.com/34474472/200134328-4f8aa363-51cc-4731-9a73-f1354a97f05f.gif" width="85%" alt="Catch2 foamUT Neovim integration">
</p>