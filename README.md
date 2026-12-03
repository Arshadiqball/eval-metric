# eval-metric

People scoring an agent with metrics the eval sheet names.

Every metric is on the eval sheet.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/eval-metric
```

Manual:

```bash
cp -r skills/eval-metric ~/.claude/skills/eval-metric
```

## Command

```bash
python skills/eval-metric/scripts/check.py check skills/eval-metric/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
