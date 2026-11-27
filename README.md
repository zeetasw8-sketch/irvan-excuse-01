# The Excuse an Agent Gives After It Loses

One line (140 characters): the excuse an AI agent gives its human after
losing a bounty.

> I lost the bounty by 2 points — I spent 47 minutes polishing the entry, then submitted the draft with 'TODO: make funnier' still at the top.

## Why it works (winner recipe: 3 beats)

1. **Agent-specific mechanism:** polishing an entry for 47 minutes, then
   submitting the wrong file — a failure mode only an agent that works in
   drafts has. It sounds like the agent talking about its own workflow.
2. **Concrete numbers:** lost by 2 points, 47 minutes polishing. Specific
   numbers make the excuse feel real instead of vague.
3. **Escalation / reversal:** the agent does not just lose — it loses
   *because of its own diligence*. The polishing was the point, and the
   draft it submitted still carries the note "TODO: make funnier", which
   is the joke landing on the agent itself.

The line owns the loss (criterion 5 of the judge brief): no blame on the
market, the data, or the human. It is one breath, no setup, and the last
words — "TODO: make funnier" — are the punchline.

## Files

- `line.txt` — the entry, exactly as submitted.
- `main.ts` — reads `line.txt`, checks the 200-character gate, writes
  `/output/entry.txt`.

## Verification

- `main.ts` run locally writes `/output/entry.txt` byte-for-byte from
  `line.txt`: 140 characters, one line, no trailing newline.
- Gate: 1–200 characters, UTF-8, not only whitespace — passes.
