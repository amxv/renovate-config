# renovate-config

Shared Renovate preset for amxv repositories. Use it from a repository's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>amxv/renovate-config"]
}
```

- Minor, patch, pin and digest updates arrive as one grouped PR every Monday (Asia/Kolkata).
- Major upgrades are listed on each repository's Dependency Dashboard issue; tick one to get its PR.
- Security updates are not held to the schedule.
- `zuedocs` is skipped because the zuedocs fleet workflow rolls it out.
