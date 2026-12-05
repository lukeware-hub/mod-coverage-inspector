# mod-coverage-inspector

English | [Português](README.pt-BR.md)

A Claude Code mod that shows the health of your project's tests in a band above the prompt, and refreshes it every
time the agent runs them.

It works with any language. It does not run your tests and does not change them: when the agent runs a test command,
the mod reads what the runner left behind (coverage and result reports) and the end of the command's output.

## Contents

- [How it works](#how-it-works)
- [What you see](#what-you-see)
- [Requirements](#requirements)
- [Install](#install)
- [Use it](#use-it)
- [What each row means](#what-each-row-means)
- [Reports it reads](#reports-it-reads)
- [Settings](#settings)
- [Update and uninstall](#update-and-uninstall)
- [Renamed from coverage-inspector](#renamed-from-coverage-inspector)
- [If something goes wrong](#if-something-goes-wrong)
- [Limits](#limits)
- [Privacy and safety](#privacy-and-safety)
- [Develop and test](#develop-and-test)

## How it works

1. **Watch.** The agent runs a command through the Bash or PowerShell tool. The mod watches the conversation rows
   (the tool_use row, then the tool_result row), so it never sits in front of the tool: Bash keeps its live output
   and its background mode.
2. **Read.** If the command is a test command, the mod looks under the repository for report files written during
   the run and reads them. With no result report, the totals line the runner printed (Jest, Vitest, pytest,
   `cargo test`, `dotnet test`, `go test`, RSpec, Maven) gives the counts. With nothing to read, the band says so
   and shows no number it cannot back up.
3. **Compare.** For coverage runs it also runs `git diff -U0 HEAD` to see which of the lines you changed are
   covered, and it checks whether files changed after the run.
4. **Draw.** The band above the prompt is updated.

## What you see

A band above the prompt, drawn like the Session Inspector and Git Inspector bands and stacked right above Git
Inspector. In the terminal it is one bordered table; on the desktop, rows of cards. When the band is too short,
`Trend`, `Slow`, `Flaky` and `Command` leave first.

An illustration of the layout (column widths adapt to the terminal):

```
╭────────────────────────────────────────────────────────────────────────────────╮
│ Coverage Inspector                                    vitest   ● failed 14:02 │
│          ╭─────────────────────┬──────────────────────┬──────────────────────╮ │
│ Run      │ runner vitest       │ took 12 s            │ scope full           │ │
│          ├─────────────────────┴──────────────────────┴──────────────────────┤ │
│ Command  │ npx vitest run --coverage                                         │ │
│          ├──────────────┬───────────────┬─────────────────┬──────────────────┤ │
│ Tests    │ total 148    │ passed 146    │ failed 2        │ skipped 0        │ │
│          ├──────────────┴─┬─────────────┴───┬─────────────┴──────────────────┤ │
│ Coverage │ lines 87.4% ▲1.2 │ branches 71%  │ functions 90.2%                │ │
│          ├────────────────┴─┬───────────────┴────┬───────────────────────────┤ │
│ Patch    │ changed lines 18/24 75% │ uncovered 6 │ worst src/auth.ts (4)       │ │
│          ├──────────────────┴─────┴──────────────┴───────────────────────────┤ │
│ Failing  │ auth > rejects an expired token  src/auth.test.ts:42  +1 more     │ │
│          ├───────────────────────────────────────────────────────────────────┤ │
│ Next     │ fix 2 failing tests, then cover 6 changed lines in src/auth.ts    │ │
│          ╰───────────────────────────────────────────────────────────────────╯ │
╰────────────────────────────────────────────────────────────────────────────────╯
```

Before any test run the band says "no test run yet, the band reads each run the agent makes". That is normal.

## Requirements

| need | why |
|------|-----|
| [Claude Code](https://claude.com/claude-code) with plugin support (a version that has `claude plugin`) | the mod runs inside it |
| A terminal at least 5 rows tall | below that the band hides its frame and keeps the rows |
| Your test runner with coverage turned on | the band needs a report on disk to show coverage numbers |

The mod has no runtime dependencies, uses no network and needs no build step.

## Install

**Option A: inside Claude Code** (type these in the chat box):

```
/plugin marketplace add lukeware-hub/mod-coverage-inspector
/plugin install mod-coverage-inspector@mod-coverage-inspector
```

**Option B: from a terminal:**

```
claude plugin marketplace add lukeware-hub/mod-coverage-inspector
claude plugin install mod-coverage-inspector@mod-coverage-inspector
```

To set the options while installing, add `--config coverageTarget=80` (see [Settings](#settings)).

**Option C: ask Claude.** Say: "install the mod-coverage-inspector plugin from the
lukeware-hub/mod-coverage-inspector marketplace". Claude runs the commands of option B.

Then **start a new Claude Code session** (or type `/reload-plugins`) so the mod is loaded. Check it with
`claude plugin list`: you should see `mod-coverage-inspector@mod-coverage-inspector`, status enabled.

## Use it

1. In a project, ask Claude Code to run your tests (for example `npm test`, `pytest` or `go test ./...`).
2. When the tests end, the **Coverage Inspector** band appears above the Git Inspector band with the result.
3. For real coverage numbers, run the tests with coverage on (`--coverage`, `--cov`, `-coverprofile`).

| you do | what you get |
|--------|--------------|
| Ask Claude to run `npm test` or `pytest --cov` | the band refreshes with counts, coverage and the next step |
| Type `/coverage` | the mod reads the newest reports on disk now and refreshes the band, for tests you ran yourself outside the session |
| Ask Claude "how healthy are the tests?" | Claude calls the `coverage_status` tool and reads the same data as JSON |
| Edit code after a run | the band marks the figures as stale |

Test commands it knows: npm, pnpm, yarn and bun scripts named `test` or `coverage`, vitest, jest, mocha, playwright,
cypress, deno, pytest, tox, nox, `coverage run`, go, dotnet, Maven, Gradle, cargo (test, nextest, llvm-cov,
tarpaulin), rspec, rails, phpunit, pest, flutter, dart, ctest, swift, mix, sbt, and `make test`. Add your own in the
settings.

## What each row means

- **Run**: the runner, how long it took, and the scope. `full` means the whole project; `partial` means a file, a
  folder or a name filter (a guess from the command, shown in the warning color). A partial run never becomes the
  baseline for the coverage change.
- **Command**: the command that ran, cut in the middle when long.
- **Tests**: total, passed, failed and skipped. Skipped tests are shown because a growing skipped count hides risk.
- **Coverage**: lines, branches and functions as percentages, and `▲`/`▼` the change since the last full run. With
  a target set, lines turn to the warning color below it.
- **Patch**: how many of the lines you changed since the last commit (`git diff -U0 HEAD`) the tests ran, how many
  did not, and the file with the most uncovered ones. Only lines a report knows count; a changed file no report
  mentions (a doc, a test, a file the runner skips) is left out, not counted as uncovered.
- **Failing**: the first failing test, with its file and line when the report has them, and how many more.
- **Slow**: the slowest test and its time (warning from 5 s).
- **Flaky**: tests that changed between passing and failing at least twice in their last ten results.
- **Trend**: the last runs as bars, for coverage and for the pass rate.
- **Stale**: files that changed after the last run finished, so the figures may no longer describe the code.
- **Next**: what to do, in order: fix failing tests, cover changed lines, reach the target, run again.
- **Note** or **Error**: what went wrong while reading, in plain words.

## Reports it reads

| Kind | Files | Written by |
| --- | --- | --- |
| LCOV | `lcov.info`, `*.lcov` | c8, nyc, vitest, jest, Dart, Rust llvm-cov, gcov, lcov |
| Cobertura | `cobertura*.xml`, `coverage*.xml` | coverage.py, pytest-cov, coverlet (.NET), many CI tools |
| JaCoCo | `jacoco*.xml` | Maven and Gradle (Java, Kotlin, Scala) |
| Istanbul | `coverage-final.json`, `coverage-summary.json` | nyc, c8, vitest, jest |
| coverage.py | `coverage.json` | `coverage json` |
| Go | `cover.out`, `coverage.out`, `coverage.txt` | `go test -coverprofile` |
| JUnit XML | `junit*.xml`, `TEST-*.xml`, `results.xml` | pytest, jest-junit, vitest, surefire, Gradle, go-junit-report, rspec, phpunit |
| TRX | `*.trx` | `dotnet test --logger trx` |

## Settings

| Option | Meaning |
| --- | --- |
| `testCommands` | Comma-separated regular expressions for test commands the built-in list does not know, such as `^\./ci\.sh, make verify`. Matched against each part of a compound command. |
| `coverageTarget` | The line coverage the project should reach, in percent. `0` turns the target off. |

To change the options later, type `/plugin configure mod-coverage-inspector@mod-coverage-inspector` in Claude Code.

## Update and uninstall

Update (then start a new session):

```
claude plugin marketplace update mod-coverage-inspector
claude plugin update mod-coverage-inspector@mod-coverage-inspector
```

Uninstall:

```
claude plugin uninstall mod-coverage-inspector@mod-coverage-inspector
claude plugin marketplace remove mod-coverage-inspector
```

## Renamed from coverage-inspector

Until 0.1.5 this mod was `coverage-inspector`. If you installed it under that name, remove the old install, then
install it again with the commands above:

```
claude plugin uninstall coverage-inspector@coverage-inspector
claude plugin marketplace remove coverage-inspector
```

The mod itself is the same; only the plugin name changed.

## If something goes wrong

- **The band does not show:** type `/reload-plugins`, then check `claude plugin list`. The band needs a terminal at
  least 5 rows tall.
- **"Marketplace file not found" or "not found in marketplace":** run the `marketplace add` line first, and check you
  typed `lukeware-hub/mod-coverage-inspector` exactly.
- **The band says "no coverage report":** your test run did not write a report. Turn coverage on in your runner
  (`--coverage`, `--cov`, `-coverprofile`).
- **Nothing happens after a test run:** the command may not be on the built-in list. Add it in the `testCommands`
  option, for example `make verify`.
- **The band appears twice or a row repeats:** you have the mod loaded from two places. Keep one, then
  `/reload-plugins`.
- **To try it from a local copy without installing:** `claude --plugin-dir .` inside the repository folder.

## Limits

- It sees commands the agent runs through Bash or PowerShell, not tests you run in another terminal. Use `/coverage`
  after those.
- Coverage needs a report on disk: turn coverage on in your runner (`--coverage`, `--cov`, `-coverprofile`, JaCoCo,
  coverlet) and let it write one of the formats above.
- A command that starts tests in the background is looked for until its reports appear, for up to ten minutes.
- It looks at most seven folders deep, skips `node_modules`, `.git`, `vendor`, virtual environments and build
  caches, and reads at most the 40 newest reports of a run.
- Per-test history (for flaky tests) keeps the last ten results of at most 300 tests that ever failed.

See the [release notes](https://github.com/lukeware-hub/mod-coverage-inspector/releases) for what each version
changed.

## Privacy and safety

- It never changes a project file, a branch, a commit or the working tree, never runs your tests, and never blocks
  or changes any tool call.
- It uses no network.
- It keeps, in the mod's own store under Claude Code's configuration folder, per project root: for the last 20 runs
  only the time, line coverage, pass rate and scope; the last run's summary; and the last ten outcomes of tests that
  ever failed. It never stores a command's output, its environment, file contents or report contents. A command line
  is stored as typed, so do not put a secret in a test command's arguments.
- Git runs with `GIT_OPTIONAL_LOCKS=0`, `GIT_TERMINAL_PROMPT=0` and `LC_ALL=C`, with no shell, and stops after 20
  seconds.
- Your `testCommands` patterns are only matched against command text; they are never executed.

See `SECURITY.md` for the full list and how to report a vulnerability.

## Develop and test

```
claude plugin validate .
claude plugin test .
bun run coverage
```

- `claude plugin test .` runs the tests inside Claude Code, against the real engine.
- `bun run coverage` runs the same sources under [Bun](https://bun.sh) with small stand-ins for the engine
  (`bun-tests/shim.ts` and `bun-tests/fake.ts`) and prints the coverage of every file in `hooks/`. Bun reports line
  and function coverage, not branch coverage. Currently 100% of both.
- `tsc -p .` type-checks the mod once Claude Code has loaded it and written its types to `.claude-plugin/types/`.

## License

MIT
