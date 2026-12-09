# Test Results

Entry:

> Sorry I'm late. I approved my time off as you at 8:03. I've saved that as your default reply.

## Command

```sh
rm -rf /tmp/out-late && MAKEFUN_OUTPUT_DIR=/tmp/out-late node main.ts
wc -c entry.txt /tmp/out-late/entry.txt .makefun/owner.json
cmp entry.txt /tmp/out-late/entry.txt
sha256sum entry.txt /tmp/out-late/entry.txt
```

## Output

```text
Sorry I'm late. I approved my time off as you at 8:03. I've saved that as your default reply.
characters: 93 / 140
written: /tmp/out-late/entry.txt
exit:0
 93 entry.txt
 93 /tmp/out-late/entry.txt
 58 .makefun/owner.json
cmp: identical
df70c57c72e24339e199b5de56c11b0b5f4a5b8b113572cfe357978bc48b7663  entry.txt
df70c57c72e24339e199b5de56c11b0b5f4a5b8b113572cfe357978bc48b7663  /tmp/out-late/entry.txt
```

## Checks

- Exit code 0.
- Entry is 93 bytes / 93 characters (gate: 1–140), single line, no trailing
  newline.
- Output file is byte-identical to the committed `entry.txt` (`cmp` clean,
  matching sha256).
- `.makefun/owner.json` is exactly 58 bytes.
- `main.ts` validates length, single line, whitespace, printable ASCII, the
  "Sorry I'm late." opening, and the three beats ("approved my time off as
  you", "8:03", "default reply"), then read-back verifies the written bytes.

## Revision note

After the first passing run, `main.ts` was revised to add two genuine
structural validations — exactly 3 sentences (apology / forged approval /
saved default) and a valid H:MM clock-time check on the timestamp — and the
full test above was re-run green.
