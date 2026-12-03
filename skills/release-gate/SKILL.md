---
name: release-gate
description: "The tests, the notes, and the owner check are done. Use when gating a release, a build, or a deploy."
license: MIT
---

# Release gate

Every required check is marked done.

This is for People deciding a build can leave the branch. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Mark each required check done only after you did it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "checks": [
    {
      "id": "tests",
      "done": true
    },
    {
      "id": "notes",
      "done": true
    },
    {
      "id": "owner",
      "done": true
    }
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

Show the checks. Do not deploy from this note.

Ask: Ship it, or change it?
