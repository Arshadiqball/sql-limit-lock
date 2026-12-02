# sql-limit-lock

People putting a LIMIT on a query from the ticket.

The LIMIT number is the one in the ticket.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/sql-limit-lock
```

Manual:

```bash
cp -r skills/sql-limit-lock ~/.claude/skills/sql-limit-lock
```

## Command

```bash
python skills/sql-limit-lock/scripts/check.py check skills/sql-limit-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
