# pg-schema-allow

People placing objects in a schema that exists.

Every schema is on the database list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pg-schema-allow
```

Manual:

```bash
cp -r skills/pg-schema-allow ~/.claude/skills/pg-schema-allow
```

## Command

```bash
python skills/pg-schema-allow/scripts/check.py check skills/pg-schema-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
