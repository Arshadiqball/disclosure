# disclosure

People stating how long a reporter waits before a public note.

The day count is the number in the policy.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/disclosure
```

Manual:

```bash
cp -r skills/disclosure ~/.claude/skills/disclosure
```

## Command

```bash
python skills/disclosure/scripts/check.py check skills/disclosure/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
