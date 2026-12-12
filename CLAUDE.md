# CLAUDE.md

Guidance for AI assistants working in this repository.

## Alke Network activity log

Major milestones of this repo's network-related work go to the central **Alke Network activity log** (Firestore
`network_log`, project `amid-7592b`). Kedo and other AIs read it to see each week's activity — network, dev, team,
foundation, community — and pick from it for updates and emails. When something major here becomes real (deployed,
released, a contract deployed, a decision made), log it once, as project `alkeshop`:

```
node <alke-app>/tools/network-log.mjs add \
  --area dev --project alkeshop --status live \
  --title "One plain line" --summary "1-3 plain sentences: what changed for people." [--public]
```

- **Catch up first:** when you start working in this repo (or when asked to check the log), run
  `node <alke-app>/tools/network-log.mjs list --project alkeshop --days 60` and compare it with `git log` since the last entry.
  If major milestones are missing, list them for the person in one short message and log only the ones they
  approve. Nothing missing → say nothing.
- Major only: not small fixes, refactors, tests or work in progress.
- `--area`: network · dev · team · foundation · community. `--status`: live · in_development · planned · done.
- `--public` only when the community may read it (Kedo may use it in emails); without it, it stays team only.
- Plain words. No personal data (members' names, emails, wallet addresses, IDs), keys, ALKE amounts or price talk;
  the command refuses most of these. `--dry` checks an entry without saving it.
- Tell the person you're working with what you logged; unsure whether it's major or public? Ask them first.
- This week so far: `node <alke-app>/tools/network-log.mjs list --days 7`. Full rules: `<alke-app>/tools/NETWORK_LOG.md` (`<alke-app>` = your local copy of the ALKE app repo,
  Alkebuleum/alke-app; its path on this machine is in your personal instructions).
