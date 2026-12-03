# model-allow

People naming a model in a prompt, a config, or an eval note.

Every model id is on the approved card.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/model-allow
```

Manual:

```bash
cp -r skills/model-allow ~/.claude/skills/model-allow
```

## Command

```bash
python skills/model-allow/scripts/check.py check skills/model-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
