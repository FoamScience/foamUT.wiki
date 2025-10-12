> [!WARNING]
> Again, this is now outdated, the switch to JSON reports made integration with text editors
> a lot easier

## Integration with text editors

> Currently, Catch2 has no official editor integration facilities, but if your editor can take it;
> you can easily configure it to do what you want when you want and in the way you want.

Catch2 already has most of the functionality required to integrate with most text editors and IDEs. The
`foamut` command provides JSON output via the `--report` flag and can be combined with Catch2's native
reporters to create rich editor integrations.

### General Integration Approach

Modern text editors (like Neovim, VS Code, Emacs, etc.) can integrate with foamUT using the following approach:

1. **Test Discovery**: Use `./foamut --list-tests -r json` to discover available tests and their metadata
2. **Test Execution**: Run specific tests with `./foamut "[test-name]" -r json --report` for detailed results
3. **Parse Results**: Process JSON output to extract assertion locations and status
4. **Display Feedback**: Show test status inline using your editor's diagnostic/virtual text APIs

### Key foamUT Features for Editor Integration

- **JSON Reporter**: Use `-r json` for machine-readable output
- **Test Listing**: `--list-tests` and `--list-tags` for test discovery
- **Selective Execution**: Tag-based filtering (e.g., `"[serial][cavity]"`) to run specific tests
- **Source Location**: Catch2 includes file paths and line numbers in JSON output
- **Report Files**: `--report` generates structured JSON reports in `reports/` directory

### Example: Neovim Integration

A sample integration with [Neovim](https://github.com/neovim/neovim) can provide real-time test feedback
directly in your editor (as shown below). This type of integration typically involves:

- Spawning `./foamut` asynchronously using your editor's job/process APIs
- Parsing JSON output to extract assertion results
- Using tree-sitter to find test cases under the cursor
- Setting diagnostics and virtual text at assertion locations

<p align="center">
<img src="https://user-images.githubusercontent.com/34474472/200134328-4f8aa363-51cc-4731-9a73-f1354a97f05f.gif" width="85%" alt="Catch2 foamUT Neovim integration">
</p>

### JSON Output Structure

The JSON reporter provides detailed test run information:

```json
{
  "metadata": {
    "name": "libName",
    "filters": "[serial][cavity]"
  },
  "test-run": {
    "test-cases": [
      {
        "name": "Test case name",
        "runs": [
          {
            "path": [
              {
                "kind": "assertion",
                "status": true,
                "source-location": {
                  "filename": "test.C",
                  "line": 42
                }
              }
            ]
          }
        ]
      }
    ],
    "totals": {
      "assertions": {
        "passed": 10,
        "failed": 0
      }
    }
  }
}
```

### Implementation Tips

1. **Environment Check**: Verify `FOAM_FOAMUT` and `WM_PROJECT` environment variables
2. **Async Execution**: Run foamut in background to avoid blocking the editor
3. **Caching**: Cache test discoveries to speed up cursor-based test execution
4. **Standalone Mode**: Use `--standalone` for tests that don't require OpenFOAM cases
5. **Multi-test Support**: Group assertions by file for batch diagnostic updates
