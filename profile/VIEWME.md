# Mafrend — Member View

> Visible only to **@Mafrend** organization members. For public visitors, see [`profile/README.md`](./README.md).

## Core Repository & Docs

- **Main Monorepo:** [`Mafrend/mafrend`](https://github.com/Mafrend/mafrend) (`core`, `server`, `notification-server`, `app/shared`, `app/androidApp`, `app/iosApp`)
- **Pull Requests:** [Open PRs](https://github.com/Mafrend/mafrend/pulls)
- **Architecture Decision Records (ADRs):** [`Documentation/Decisions/`](https://github.com/Mafrend/mafrend/tree/master/Documentation/Decisions)
- **Self-Review & PR Checklist:** [`Documentation/Development/Self_Review_Checklist.md`](https://github.com/Mafrend/mafrend/blob/master/Documentation/Development/Self_Review_Checklist.md)

## Quick Dev Commands

```bash
# Format & Checks (mandatory before PR/merge)
./kotlin do ktfmtFormat
./kotlin check ktfmtCheck
./kotlin check mafrendCheck

# Build (Debug only)
./kotlin build -m androidApp -v debug
./kotlin build -m server -v debug
./kotlin build -m iosApp -p iosSimulatorArm64 -v debug

# Tests
./kotlin test -m shared -p android
env -u TEST_DATABASE_URL ./kotlin test
```

## Production Endpoints

- **Production Web / API:** [https://mafrend.com](https://mafrend.com)
- **Blossom Media Server:** [https://blossom.mafrend.com](https://blossom.mafrend.com)
