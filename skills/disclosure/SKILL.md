---
name: disclosure
description: "Checks that the day count is the number in the disclosure policy. Use when writing a disclosure timeline."
license: MIT
---

# Disclosure window

The day count is the number in the policy.

This is for People stating how long a reporter waits before a public note. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "spec": "policy disclosure window 90",
  "anchor": "disclosure window",
  "draft": "The disclosure window is 90 days."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
