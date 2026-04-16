# Commit Convention — Regulatory Rules Updates

## Format

```
[YYYY-MM-DD] Source: <official-reference> — <change description>
```

## Example

```
[2026-10-15] Source: URSSAF barème 2027 (JO 31/12/2026) — Mise à jour seuils micro-entrepreneur 2027 : BIC services 87 000€, BNC 87 000€
```

## Required fields

- **Date**: ISO format YYYY-MM-DD
- **Source**: Official document reference (JO date, URSSAF circular, BOFiP article)
- **Change**: What changed and the new values

## Tagging

Every merged update must be tagged:

```bash
git tag v{YYYY}.{N} && git push --tags
```

Examples: `v2026.1`, `v2026.2`, `v2027.1`

## Rollback

See the app repository: `src/lib/rules-engine/RULES_ENGINE.md`
