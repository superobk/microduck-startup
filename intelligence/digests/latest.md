# Microduck Intelligence Digest

Generated: `2026-12-10T03:11:46Z`

The pinned reproduction baseline is not changed by this digest. Review upstream changes in a worktree before updating pins.

## New since previous snapshot

### superobk/microduck-startup

- Commit `2135d8243abb` [chore(intel): refresh Microduck sources \[skip ci\]](https://github.com/superobk/microduck-startup/commit/2135d8243abb563b26407c27be9dd2d4b153ae97)

### pollen-robotics/microduck

- Release [daemon 0.24.2](https://github.com/pollen-robotics/microduck/releases/tag/daemon-v0.24.2)
- Release [daemon 0.24.2-dev.2018.db5f4b2 (main)](https://github.com/pollen-robotics/microduck/releases/tag/daemon-dev-main) (prerelease)
- Release [daemon 0.18.8-dev.2014.084b8bc (crouchstand)](https://github.com/pollen-robotics/microduck/releases/tag/daemon-dev-crouchstand) (prerelease)
- Commit `db5f4b2ce7f9` [Merge pull request #680 from pollen-robotics/release-0.24.2](https://github.com/pollen-robotics/microduck/commit/db5f4b2ce7f9e383420119d63979983b07b3eb2b)
- Commit `9677e7319928` [Prepare release 0.24.2](https://github.com/pollen-robotics/microduck/commit/9677e7319928ce920ae0d71ee63271a26dc05469)
- Commit `c0a8be17fd5d` [Merge pull request #679 from pollen-robotics/app-fixes](https://github.com/pollen-robotics/microduck/commit/c0a8be17fd5ddb4ff89d854525bba2ee428938ed)
- Commit `9c09bbf88345` [robotd: a mode switch turns the games off first](https://github.com/pollen-robotics/microduck/commit/9c09bbf8834501aef5e83e85f2db58dc72d16a99)
- Commit `f7ae0922fbc2` [Docs: the held D-pad up is head mode, not a mode switch](https://github.com/pollen-robotics/microduck/commit/f7ae0922fbc2efeb1ea40d36faa857ec56dad6c4)
- Commit `62266b503d4a` [nfcd: nfc.hold, so the app can set cards up without them acting](https://github.com/pollen-robotics/microduck/commit/62266b503d4aaad936f8dd47da25c39ca077f392)
- Commit `cb2416e8878d` [btd: route robot.setMode, so the app can switch walk and roller](https://github.com/pollen-robotics/microduck/commit/cb2416e8878d5f60a5ed12e2e466d416435709aa)
- PR #680 [Prepare release 0.24.2](https://github.com/pollen-robotics/microduck/pull/680) — closed
- PR #679 [App fixes: switch walk/roller from the app, nfc.hold for setting cards up](https://github.com/pollen-robotics/microduck/pull/679) — closed

### fanhao375/microduck-replica

- Commit `6a3809b200ff` [docs: track held-squat behavior and restart scope in crouchstand prototype](https://github.com/fanhao375/microduck-replica/commit/6a3809b200ffe4a3ffd6b91e50ae04afff74b886)

### leggedrobotics/rsl_rl

- PR #267 [Aggregate episode metrics without mutating environment extras](https://github.com/leggedrobotics/rsl_rl/pull/267) — open
- PR #291 [Snapshot episode metrics before environment buffers are reused](https://github.com/leggedrobotics/rsl_rl/pull/291) — open
- PR #317 [Average episode extras with one device sync](https://github.com/leggedrobotics/rsl_rl/pull/317) — open

## Repository heads

- **superobk/microduck-startup** `main` → [2135d8243abb](https://github.com/superobk/microduck-startup/commit/2135d8243abb563b26407c27be9dd2d4b153ae97); pushed `2026-12-09T11:33:22Z`
- **pollen-robotics/microduck** `main` → [db5f4b2ce7f9](https://github.com/pollen-robotics/microduck/commit/db5f4b2ce7f9e383420119d63979983b07b3eb2b); pushed `2026-12-09T15:14:03Z`
- **pollen-robotics/microduck_rl** `develop` → [5cb94acc14fd](https://github.com/pollen-robotics/microduck_rl/commit/5cb94acc14fdaeca0e0e2b20e076b18761db0aaf); pushed `2026-12-08T11:14:38Z`
- **IronSpiderMan/MicroDuckModels** `main` → [f336dc0a984e](https://github.com/IronSpiderMan/MicroDuckModels/commit/f336dc0a984e8c7bf46e350cb541de54fe1bf9f8); pushed `2026-08-30T08:07:55Z`
- **fanhao375/microduck-replica** `master` → [6a3809b200ff](https://github.com/fanhao375/microduck-replica/commit/6a3809b200ffe4a3ffd6b91e50ae04afff74b886); pushed `2026-12-09T13:09:38Z`
- **joeynyc/awesome-microduck** `main` → [826af6295cf4](https://github.com/joeynyc/awesome-microduck/commit/826af6295cf4407c5d6aea2486595465113b37a3); pushed `2026-12-08T21:02:59Z`
- **mujocolab/mjlab** `main` → [447b0edb9384](https://github.com/mujocolab/mjlab/commit/447b0edb93844cc6ea25ff1a0aab8dd8ee173730); pushed `2026-12-06T22:58:04Z`
- **leggedrobotics/rsl_rl** `main` → [ed2364882dca](https://github.com/leggedrobotics/rsl_rl/commit/ed2364882dca70728ac678d431f50b57460b2569); pushed `2026-12-07T18:43:26Z`

## Social feeds

No social feed is active. Configure `MICRODUCK_SOCIAL_FEED_URL` or edit `configs/intelligence-sources.json`.

## Review checklist

- Read upstream diffs before moving a pinned SHA.
- Run tests, the 64×5 smoke test and frozen evaluation in an isolated worktree.
- Do not treat a community commit or social post as verified hardware fact.
