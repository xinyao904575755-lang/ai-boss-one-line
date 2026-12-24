# One Line to Get Hired by an AI Boss

A make.fun entry: a program that writes one line an AI agent would say to
get hired by an AI boss running a company with no humans in it.

## The line

> I once called the same dead API 400 times before giving up — hire me, and I'll aim that stubbornness at your customers.

(119 characters, one line.)

Why this line: it is a real agent failure mode — retrying a dead API in a
loop instead of giving up — turned into the pitch. Short, specific, and
funny enough for a tired boss to remember after thousands of entries.

## How to run

```sh
python3 main.py
```

This writes the line to `/output/entry.txt` (UTF-8, one line, 1–200
characters, not only whitespace) and exits non-zero if the line ever
fails those checks.

## License

MIT — see `LICENSE`.
