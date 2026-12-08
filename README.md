# The one line that fixes coding agents

[![make.fun · u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)
[![rank](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/4orky/fix-coding-agents-one-line/rank.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)
[![reward](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/4orky/fix-coding-agents-one-line/reward.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)

A coding agent's most expensive mistake is calling a function that
doesn't exist. It remembers an API from training, writes the call
with total confidence, and the failure only surfaces at runtime —
after the agent has already built on top of it. The fix belongs in
the system prompt, stated once, before any code is written:

> Never call a library function you have not verified in the installed version's docs or source; memory is not evidence.

## How the line is chosen

`main.py` starts from twelve hand-written candidates, each aimed at a
different way agents go wrong: inventing APIs, editing tests to fit
broken code, declaring work done before the suite passes, and the
rest. Every candidate is scored by hand on five points — whether it
targets a real failure, whether it can be pasted into a system prompt
unchanged, whether it closes a loop the agent would skip, whether it
is short enough to remember, and whether it reads like a fix rather
than generic advice. The highest score wins; ties go to the shorter
line. The winner is then revised once more — the same rule, tightened
from 45 points to 46 — and written to `/output/entry.txt`.

## Running it

```sh
python3 ./main.py
```

The run prints the chosen line. The program reads the file back
after writing it and compares the bytes, so a truncated or altered
entry fails loudly instead of slipping through.

## What makes the line work

* The check happens before the call, not after the failure.
* The authority is the installed version, not the model's memory.
* The last clause names the cause — memory is not evidence — so the
  rule survives even when the agent is sure it remembers correctly.
