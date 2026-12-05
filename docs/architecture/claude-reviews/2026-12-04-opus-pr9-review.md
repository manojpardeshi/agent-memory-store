# Claude Opus review of improvement-week rollup — December 4, 2026

## Review method and result

Claude Code 2.1.337 does not accept `-o`. I used its supported print mode with
`claude -p --model opus`, read-only `Read,Glob,Grep` tools, and a diff of PR #9 against
`origin/main`. The selected model reported by Claude was `claude-opus-5-5`. A second
read-only Opus pass reviewed the fixes. Neither pass ran the project tests or made
paid Kimi benchmark calls. Claude review calls cost about $1.41 in total.

The initial pass found **no verified blocking issue** in the hard-delete, replay,
correction, expiry, export and backup publication, status, or CLI/MCP changes. It
raised two low-severity paid-runner findings and one unverified Mem0 watchdog concern.

## Findings resolved in the review branches

| Finding | Resolution |
| --- | --- |
| A local answer-budget refusal left `in_flight_question` set even though no API request was sent. | PR #6 now checks the answer request's budget before writing the marker. |
| Successful paid answer and judge calls were only saved after the full question, leaving partial cost and responses absent if a later call failed. | PR #6 now checkpoints cost, request hash, response, and usage after each returned call, while keeping the in-flight marker until the question completes. |
| A `SIGALRM` deadline could be caught by Mem0's broad `except Exception` handlers. | The pinned Mem0 v2.0.15 source confirms those handlers in the add path. PR #4 makes `QuestionDeadlineExceeded` inherit `BaseException`, and an offline regression verifies that third-party `except Exception` does not catch it. |

The second Opus pass confirmed these changes. Inspection of [pinned Mem0 v2.0.15
source](https://github.com/mem0ai/mem0/blob/v2.0.15/mem0/memory/main.py) also found a
`ThreadPoolExecutor` in entity-boost search. The comparator calls
`Memory.search`, which can enter this path when the query has extracted entities.

## Remaining limits

- A Kimi HTTP response that fails model, finish-reason, content, usage, or cost
  validation may have been billed without a usable cost record in the local report.
  The in-flight marker prevents automatic replay, but an operator must reconcile
  provider billing before continuing. The crash window between a successful response
  and its local checkpoint has the same conservative stop behavior.
- The answer's budget is checked before the in-flight marker. A later judge's local
  budget or per-call check can still stop after earlier calls were paid. Completed
  calls remain in the ledger, and automatic resume stays blocked because the runner
  has no verified partial-question continuation path.
- The Mem0 watchdog uses `SIGALRM`, so it applies only on platforms where that
  signal is available and to work interrupted by the signal on the main thread.
  If a deadline fires while `Memory.search` is waiting in its entity-boost
  `ThreadPoolExecutor` context, the executor may wait for a worker to finish before
  the exception leaves that context. The per-question wall-clock limit is therefore
  best effort for this path.

These limits do not create an automatic duplicate paid request. A future runner
change could add a validated partial-question resume protocol and stronger provider
response accounting; neither is needed to merge the local-first product changes.

## Verification after fixes

The rollup branch passed **376 Python tests**, `uv run ruff check .`,
`uv lock --check`, `uv build`, and `git diff --check`. The paid Kimi path was tested
offline with stubs; no paid benchmark was run.
