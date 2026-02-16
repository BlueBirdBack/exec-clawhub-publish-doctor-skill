# exec-clawhub-publish-doctor

An OpenClaw skill to diagnose and mitigate common ClawHub publish/inspect errors (especially noisy `Exec`-prefixed failures in automation logs).

## Includes

- `SKILL.md`
- `scripts/clawhub_preflight.sh`
- `scripts/clawhub_publish_safe.sh`
- `references/error-map.md`
- `dist/exec-clawhub-publish-doctor.skill`

## Quick start

```bash
bash scripts/clawhub_preflight.sh
bash scripts/clawhub_publish_safe.sh ./skills/my-skill my-skill "My Skill" 1.0.0 "Initial release"
```
