---
name: model-allow
description: "Checks that every model id is on the approved card. Use when writing a model setting or an eval config."
license: MIT
---

# Model ids

Every model id is on the approved card.

This is for People naming a model in a prompt, a config, or an eval note. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "schema": [
    "claude-sonnet-4",
    "claude-haiku-4",
    "gpt-4.1"
  ],
  "used": [
    "claude-sonnet-4",
    "claude-haiku-4"
  ]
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
