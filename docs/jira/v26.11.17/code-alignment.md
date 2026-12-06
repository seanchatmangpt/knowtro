# code-alignment — knowtro v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/knowtro`
- Branch at generation: v3
- HEAD: 9a6e9ee2d67afc39c0db81f827cd51412f73d4de
- Tracked files: 490
- Tracked docs markdown: 49

## Build manifests (tracked at the commit above)
- `package.json`
- `Justfile`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 23
- `.devcontainer`: 1
- `.github`: 9
- `.lh`: 1
- `docs`: 60
- `examples`: 62
- `lib`: 6
- `playground`: 6
- `scripts`: 5
- `src`: 196
- `test`: 121

## Prior doc waves
- `docs/jira/v26.9.19`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/knowtro
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
