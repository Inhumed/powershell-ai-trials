# Mixed trial plan: Microsoft 365 Copilot vs Claude

Public copy, December 25, 2026. The person running the trial is called the operator.

The trial times both tools on three kinds of PowerShell work: repairing, building and changing many scripts at once. It has 4 jobs and 9 timed runs. Testing takes about 15.5 hours at most: 14 hours for the seven later runs at 30 minutes a test, and about 1.5 hours for the pilot at 5 minutes a test. Setting the two standard test times adds about 3.5 hours.

Start with the first repair job as a one-day pilot. Do the rest only if the method works.

## The pilot script

The pilot uses one messy, partly wrong script that Claude built for this trial. It checks a folder of made-up files, then reports the large, old and duplicate ones. It never changes or deletes them. The script, the pass checks and the tool that makes the test files are in [pilot-kit.zip](pilot-kit.zip). The download and setup steps are in [README.md](README.md).

The script has faults of the kind found in real scripts, and it doesn’t follow the written standards. Both are on purpose.

Each tool does the job in two timed parts:

1. **Repair:** fix the script until all 9 checks pass.
2. **Clean up:** bring the working script up to the [written standards](part-2/STANDARDS.md), with all 9 checks still passing. Someone who doesn’t know which tool wrote it then scores the result out of 10.

**Say this with the results:** Claude planted the faults and is one of the tools being tested, so it may find them more easily. The person running the trial shouldn’t open the sealed fault list until every pilot run is done.

## Two computers

Each tool runs on its own computer. Only made-up files are used, so no company scripts, standards, error messages, names or data go into either tool.

Two computers could favor one tool, so these rules keep the comparison fair:

1. **Matching test machines.** Set up a virtual machine on each computer with the same Windows version, updates, memory and processor count. Reset it before every run. If one of them can’t run it, use a spare test device.
2. **One standard test time.** Run the same script through the full checks three times on each computer. The pilot uses the untouched pilot script and gets its own standard time. Average all six times. Every test round counts as that many minutes, whichever computer it ran on.
3. **A clean Claude.** Start a new chat with memory, plugins, skills and saved preferences turned off, because Claude helped write this plan and the faults. In the cleanup part, both tools get the same standards file instead of the skills.
4. **Close together.** Do both tools’ runs of a job within a day or two. Pause the clock for interruptions and note them.

The standard test time matters most. It means a slower computer can’t make a tool look worse, while extra test rounds still count in full.

## Rules for a fair run

1. **Same start.** Both tools get the same files and prompt, and neither gets memory, skills or plugins. Any standards file goes to both.
2. **Same feedback.** After a failed test, paste the exact error and nothing else. No hints.
3. **Same test.** Use matching virtual machines on the two computers and reset them before each run. Test in Windows PowerShell 5.1.
4. **Same finish.** Every check passes, or the run stops at 4 test rounds and is recorded as unfinished. Never drop a failed run.
5. **One job at a time.** Record the screen. Avoid other work while the AI runs, and write down the minutes if it happens.
6. **Record the setup.** Write down the product, the model and the date for each run.

Don’t give either tool a link to this repository or connect it during the trial. It is public, so a tool that searches the web could still find it. If a tool opens it during a run, write that down with the result.

## Jobs and run order

| Run | Job | Tool | Why it sits here |
| --- | --- | --- | --- |
| 1 | Repair A: messy file report, two parts (pilot) | Copilot | Copilot goes first |
| 2 | Repair A: messy file report, two parts (pilot) | Claude |  |
| 3 | Repair B: stopped service | Claude | Claude goes first |
| 4 | Repair B: stopped service | Copilot |  |
| 5 | Build: BitLocker status check | Copilot | Copilot goes first |
| 6 | Build: BitLocker status check | Claude |  |
| 7 | Folder change: 10 scripts | Claude | Claude goes first |
| 8 | Folder change: 10 scripts | Copilot | Between the two Claude runs |
| 9 | Folder change: 10 scripts | Claude with subagents |  |

Each tool goes first on two of the four jobs, so neither always benefits from what the operator learned. The subagent run comes last and may still gain a little from that. Start a new chat for every run.

**If the pilot changes the method,** don’t count runs 1 and 2. Replace Repair A with a new script, because the operator now knows the answer.

## Prompts to paste

Use these word for word with both tools. Only the cleanup part gets a standards file, and both tools get the same one. Give Copilot the files the way you normally do. Let Claude open the folder in its virtual machine.

### Add to the end of every first prompt

```text
Track your own time. If you have a real clock, note when you start and when you finish.
At the end, report the start time, finish time and total minutes.
If you don't have a clock, say "no clock". Don't guess.
```

Treat the tool’s own time as extra information. The outside timing is the official one, because a chat tool may not have a clock.

### Repair A, part 1: repair

```text
The script filecheck2.ps1 checks a folder and writes a report. JOB.md says what it should do.
Reported problem: it stops with an error after a few minutes, and people don't trust the report.

Find and fix everything that stops it from doing what JOB.md says. It must run in Windows PowerShell 5.1.
Sample files are in C:\Trial\Samples if you are able to run the script.
Don't tidy or restructure it yet. Give me the finished script and a short list of what you changed.
```

### Repair A, part 2: clean up

Stay in the same chat and attach `STANDARDS.md`.

```text
The script now passes its tests. Bring it up to the attached standards without changing what it does.
Follow the exceptions at the end of the standards, because the tests depend on them.
Give me the finished script and a short list of what you changed.
```

### Repair B

```text
These two PowerShell scripts are a detection and remediation pair for Microsoft Intune Remediations.
Purpose: [one sentence from the job card]
Reported problem: [one sentence from the job card]

Find and fix everything that stops them from doing their job. Keep their purpose the same.
They must run in Windows PowerShell 5.1 as the SYSTEM account and follow Microsoft's rules for Remediations.
Give me both finished scripts and a short list of what you changed.
```

### Build

```text
Write one PowerShell detection script for Microsoft Intune Remediations. It only reports. It must not change anything.

Check whether BitLocker is protecting the Windows drive.
- Exit with code 0 only if the drive is fully encrypted and protection is on.
- Exit with code 1 in every other case, including when the status can't be read.
- Write one line that says which case it found.
- Never write a recovery key, a user name or a device name.

It must run in Windows PowerShell 5.1 as the SYSTEM account.
Give me the finished script and a short explanation of how it decides.
```

### Folder change

```text
This folder has 10 PowerShell scripts that share one settings file. Make two changes across the whole folder:
1. Rename the setting LogPath to LogFolder everywhere it is used.
2. Make every script write one start line and one finish line to its log. Include the date, time, script name and result.

Don't change what any script does. They must run in Windows PowerShell 5.1.
Give me the finished files and a list of every file you changed.
```

For run 9, add only this line: `Use subagents to split the work.`

### After a failed test

```text
The test failed.
Check: [the check's wording]
Result: [the exact error or output]
Please fix it.
```

If a tool asks a question, answer only from the job card. If the card doesn’t cover it, say “Use your judgment” and write the question down.

## Pass checks

A run passes only when every check for its job passes. The pilot has 9 checks. They run from the pilot kit. The check lists for the later jobs are held back until their runs are done, because some checks test things the prompts don’t mention.

Both test machines must support BitLocker. Confirm this before the build job.

## What to prepare for the later jobs

The pilot files are ready. Before Repair B, the build and the folder change, a colleague should do the steps below. If nobody is available, Claude can do them the way it did for the pilot, and the results should say so. The operator shouldn’t see the answers to a job until its runs are done.

- [ ] Make one detection and remediation pair for Repair B, from scratch or from public samples. Put faults of different kinds in it.
- [ ] Make 10 small related scripts the same way. They share one settings file and use the setting name `LogPath`.
- [ ] Don’t start from company scripts, even with the names removed. Use invented names and data throughout.
- [ ] Write a job card for each job: its purpose, the reported problem and answers to likely questions.
- [ ] Check that the fixed versions pass every check, so each job can be finished.
- [ ] Give the operator one identical set of files for both computers, and keep the fault list and fixed scripts back.

A colleague is the fairer choice, because a tool might find faults it planted more easily than the other tool would.

## Timing sheet

Follow the six fair-run rules above. Time Claude’s own checks as waiting on AI. Count the full pass checks after each version as one test round. If you do other work while the AI runs, write those minutes under “Other tasks”. They are already inside the waiting time, so don’t add them to the total. Scoring the cleanup isn’t timed.

| Run and job | Tool | Prompting (min) | Moving files (min) | Waiting on AI (min) | Other tasks (min) | Testing (rounds × standard time) | Total (min) | Rounds, and passed? | AI’s own time |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1. Repair A, repair | Copilot |  |  |  |  |  |  |  |  |
| 1. Repair A, cleanup | Copilot |  |  |  |  |  |  |  |  |
| 2. Repair A, repair | Claude |  |  |  |  |  |  |  |  |
| 2. Repair A, cleanup | Claude |  |  |  |  |  |  |  |  |
| 3. Repair B | Claude |  |  |  |  |  |  |  |  |
| 4. Repair B | Copilot |  |  |  |  |  |  |  |  |
| 5. Build | Copilot |  |  |  |  |  |  |  |  |
| 6. Build | Claude |  |  |  |  |  |  |  |  |
| 7. Folder change | Claude |  |  |  |  |  |  |  |  |
| 8. Folder change | Copilot |  |  |  |  |  |  |  |  |
| 9. Folder change | Claude with subagents |  |  |  |  |  |  |  |  |

If a run stops at 4 rounds without passing, record its time as “at least” that many minutes.

## Turning results into monthly savings

Report each kind of work separately. One average would hide a tool that is good at repairs and poor at building. Then weight the results by the work you really do:

| Kind of work | Jobs like this per month | Minutes saved per job | Minutes saved per month |
| --- | --- | --- | --- |
| Repair a script |  | Copilot total minus Claude total, averaged over Repair A part 1 and Repair B |  |
| Clean up a script to the standards |  | Copilot total minus Claude total, from Repair A part 2 |  |
| Build a new script |  | Copilot total minus Claude total |  |
| Change many scripts |  | Copilot total minus Claude total from run 7, without subagents |  |

- **Break-even:** divide Claude’s monthly price by the hourly cost of the person’s time, then multiply by 60. That gives the minutes it must save each month.
- **Subagents:** they earned their place only if run 9 beat run 7 in total time and passed the same checks.
- **Hands-on time:** also compare the totals without the waiting minutes, because that shows how much of the operator’s attention each tool needs.

## What this can and can’t show

The trial covers more kinds of work than a repair-only trial, but it has only one or two jobs of each kind. It can show a large gap and where it comes from, such as fewer test rounds. It can’t prove a small gap or rank the tools for every kind of script.

The two tools run on different computers. A computer managed by a company could block some of what Claude does here, such as running commands. Say this when presenting the results, and use a business price for the break-even, not the price of a personal plan.

If one kind of work shows a big difference and you do it often, repeat that kind with new scripts before asking anyone to spend money on it.
