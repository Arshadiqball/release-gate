# release-gate

People deciding a build can leave the branch.

Every required check is marked done.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/release-gate
```

Manual:

```bash
cp -r skills/release-gate ~/.claude/skills/release-gate
```

## Command

```bash
python skills/release-gate/scripts/check.py check skills/release-gate/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
