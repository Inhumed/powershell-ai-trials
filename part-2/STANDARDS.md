# PowerShell standards for part 2

Give this same text to both tools, in part 2 only.

1. **Names:** functions use an approved Verb-Noun name. Variables use full words that say what they hold, with the unit where it matters. Use full cmdlet and parameter names, never aliases.
2. **Layout:** 4-space indent, opening brace on the same line, lines of 120 characters at most.
3. **Structure:** one job per function, about 50 lines at most. The main flow reads like a summary. Logic that appears three times moves into a function.
4. **Help:** the script and every function have a help block with a synopsis, each parameter and an example.
5. **Comments:** explain why, not what. No commented-out code, change logs, dates or author names.
6. **Parameters:** typed and validated. No hardcoded paths.
7. **Safety:** start with `#Requires -Version 5.1`, `Set-StrictMode -Version Latest` and `$ErrorActionPreference = 'Stop'`. Wrap risky file work in `try`/`catch` with a clear message. Anything that writes, changes or deletes supports `-WhatIf`.
8. **Output:** use `Write-Verbose` for progress and `Write-Warning` for problems, not `Write-Host`. Write files as UTF-8.
9. **Exit codes:** 0 means done, 1 means finished with problems, 2 means it could not run.
10. **Compatibility:** Windows PowerShell 5.1 only. No syntax or parameters that need PowerShell 7, and no extra modules.
11. **Speed:** don't repeat slow work when one pass would do.

## Exceptions for this trial

Keep the file name, the three parameter names, and the names and contents of both output files. The tests depend on them. Don't write separate Pester tests, because the 9 pass checks cover that here.
