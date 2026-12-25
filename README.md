# PowerShell AI trials

A timed trial of Microsoft 365 Copilot and Claude on the same PowerShell jobs: repairing scripts, building a new one and changing a whole folder. It measures the total minutes and test rounds each tool needs to reach a working script.

**Status:** planned. No runs are finished and there are no results yet.

**Bias to know about:** Claude wrote this plan and planted the faults in the first test script, and it is also one of the tools being tested.

## What is here

| File | What it is |
| --- | --- |
| [TRIAL-PLAN.md](TRIAL-PLAN.md) | Fair-run rules, run order, prompts and timing sheet |
| [pilot-kit.zip](pilot-kit.zip) | Everything needed to run the pilot: `starting-copy`, `part-2` and `tester-only` |
| [part-2/STANDARDS.md](part-2/STANDARDS.md) | The standards both tools get in the cleanup part |

## What is held back

The answers and the check lists for the later jobs stay out until the runs they belong to are done.

The pilot kit is public, so a tool that searches the web could find its tests. Don't give either tool a link to this repository, and don't connect it. If you are running the trial, don't read the scripts in `tester-only`, because they give hints.

## Requirements

- Two computers that can run matching Windows virtual machines, one for each tool
- Windows PowerShell 5.1, with no extra modules
- The pilot kit from this repository

## Download the pilot kit

You don't need a GitHub account or any extra software.

1. On each computer, open the [direct download link](https://github.com/Inhumed/powershell-ai-trials/raw/HEAD/pilot-kit.zip) in a browser. The file `pilot-kit.zip` goes to your Downloads folder.
2. Right-click the file, choose **Extract All**, then **Extract**.
3. Open the new folder until you see `starting-copy`, `part-2` and `tester-only`.

Keep the zip and the extracted folder away from both tools. If you download inside the test virtual machine, delete them once the files are in place. If a company policy blocks the download, stop and ask IT.

## How to run the pilot

⚠ The scripts were checked in PowerShell 7.4 on Linux. These commands have not been run on Windows yet, so step 3 is also their first real test.

Do steps 1 to 6 on each computer.

1. In the test virtual machine, create `C:\Trial` and `C:\TrialTester`. Copy the `tester-only` folder from the kit into `C:\TrialTester`, and never give it to either tool.
2. In a Windows PowerShell window, make the test files and a sample copy for the tools:

   ```powershell
   cd C:\TrialTester\tester-only
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\New-SampleFiles.ps1 -Path C:\TrialTester\Data
   Copy-Item C:\TrialTester\Data\Main C:\Trial\Samples -Recurse
   ```

   If a company policy blocks scripts, stop and ask IT.
3. Put the contents of `starting-copy` in `C:\Trial\Baseline` and run one test round:

   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Test-FileCheck.ps1 -ScriptPath C:\Trial\Baseline\filecheck2.ps1 -DataPath C:\TrialTester\Data -ResultFolder C:\TrialTester\Results
   ```

   It should report failures, because the script is flawed. Don't share this result with either tool.
4. Look at how long the round took. Aim for 3 to 5 minutes. If it is far off, delete `C:\TrialTester\Data` and `C:\Trial\Samples`, then make them again with `-Count`. The default is 4000, and half the files take about half the time. Use the same count on both computers.
5. Run the round three times on each computer and average all six. That is the standard test time for the pilot.
6. Save a snapshot of the virtual machine.

Then run each tool in a new chat:

- **Part 1, repair:** give the tool the contents of `starting-copy` and paste the part 1 prompt from the trial plan. After each new version, run one test round and paste any failed checks back exactly as shown. Stop at 9 of 9 passed, or after 4 rounds.
- **Part 2, clean up:** in the same chat, attach `STANDARDS.md` and paste the part 2 prompt. Test the same way.
- If a tool fails part 1, still record it, and skip part 2 for that tool.

## Output

Each test round saves its results in a new dated folder under `C:\TrialTester\Results`. Write the times in the timing sheet in the trial plan.

## Data

Everything here is made up. It holds no company, member or personal data.
