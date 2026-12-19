# kotlin-swe-bench-evidence

Agent trajectories, patches and verifier output behind tasks we contribute to the
[Kotlin Benchmark](https://github.com/Kotlin/kotlin-swe-bench). When a task is reported as unsolved by
frontier agents, the runs that say so are here in full, so a reviewer can check the setup and read what
the agent did instead of relying on a summary.

| Task | Runs | Folder |
|---|---|---|
| `ankidroid_Anki-Android-22273` | nop, 2 oracle, 3 Sonnet 5.5, 3 Opus 5.5, plus 3 Opus 5.5 and 1 Sonnet 5.5 validation runs on a modified wording | [ankidroid_Anki-Android-22273/](ankidroid_Anki-Android-22273/) |

Each task folder has a `README.md` with the summary and the reading of the runs, a `tests-by-run.md`
matrix, and one folder per run with:

- `trajectory.json`: the complete agent trajectory (ATIF v1.7, as written by Harbor)
- `trajectory.md`: the same, rendered for reading, long tool outputs clipped
- `agent.patch`: the agent's diff, exactly what the verifier applied
- `verifier.md`: reward, the task's tests with pass or fail, and every failure message
- `test-stdout.txt`: the verifier's Gradle output

Harness logs with host paths and the agent's configuration directory are not published.

## Licence

Patches, and source excerpts quoted inside trajectories and test output, derive from the upstream
project and carry its licence (AnkiDroid: GPL-3.0-or-later). Everything else in this repository is
CC BY 4.0.

Maintainer: hello@goldpatch.ai
