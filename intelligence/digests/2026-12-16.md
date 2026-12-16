# Microduck Intelligence Digest

Generated: `2026-12-16T08:38:32Z`

The pinned reproduction baseline is not changed by this digest. Review upstream changes in a worktree before updating pins.

## New since previous snapshot

### superobk/microduck-startup

- Commit `db01e8454554` [chore(intel): refresh Microduck sources \[skip ci\]](https://github.com/superobk/microduck-startup/commit/db01e84545545b1c673a1f964d5561f174d62e59)

### pollen-robotics/microduck

- Release [daemon 0.24.2-dev.2089.dab3a9f (claude/missing-skill-costs-only-itself)](https://github.com/pollen-robotics/microduck/releases/tag/daemon-dev-claude/missing-skill-costs-only-itself) (prerelease)
- Release [daemon 0.24.2-dev.2090.4000df1 (autonomous-object-grasping)](https://github.com/pollen-robotics/microduck/releases/tag/daemon-dev-autonomous-object-grasping) (prerelease)
- Release [daemon 0.24.2-dev.2071.36daac7 (state-under-var-lib-robot)](https://github.com/pollen-robotics/microduck/releases/tag/daemon-dev-state-under-var-lib-robot) (prerelease)
- Commit `7ada5019dd13` [Merge pull request #707 from pollen-robotics/vetbook-falls](https://github.com/pollen-robotics/microduck/commit/7ada5019dd130e936027dfdf7a367f7cc9b6bbac)
- Commit `c0321fdee0a3` [The duck's colour and stickers live on the robot, and on its vet book card](https://github.com/pollen-robotics/microduck/commit/c0321fdee0a3e77a6d43fd1fcd57b4e3e151f32c)
- Commit `5698c37ede79` [vetbook: a fall is counted from standing, once per tumble](https://github.com/pollen-robotics/microduck/commit/5698c37ede7998c25412731272a27b5bac884951)
- PR #711 [fetch: back to the v2 grasp by default](https://github.com/pollen-robotics/microduck/pull/711) — closed
- PR #709 [robotd: a configured skill that will not load costs that skill, not every policy](https://github.com/pollen-robotics/microduck/pull/709) — open
- PR #686 [Emotions play in each duck's own voice](https://github.com/pollen-robotics/microduck/pull/686) — open
- PR #705 [Keep the map, autod's memory and endurance runs under /var/lib/robot](https://github.com/pollen-robotics/microduck/pull/705) — open

### fanhao375/microduck-replica

- Commit `fa53d8a20ea9` [docs: track daemon 2071 state paths and closed Yocto proposal 178](https://github.com/fanhao375/microduck-replica/commit/fa53d8a20ea96939d17b5bdba7d13dc0a22f58d0)
- Commit `f96155082aa3` [docs: track grasping draft 2068, camera yaw and PR 702 retirement](https://github.com/fanhao375/microduck-replica/commit/f96155082aa30351057f0b868ae38c023976a184)
- PR #90 [feat(wii): expand Wii Remote controls and show live stick travel in Studio](https://github.com/fanhao375/microduck-replica/pull/90) — open

### mujocolab/mjlab

- PR #1328 [Fix joint indexing for entities with non-actuated ball joints](https://github.com/mujocolab/mjlab/pull/1328) — open
- PR #1401 [Seed position targets from joint state writes instead of a cleared mask](https://github.com/mujocolab/mjlab/pull/1401) — open

## Repository heads

- **superobk/microduck-startup** `main` → [db01e8454554](https://github.com/superobk/microduck-startup/commit/db01e84545545b1c673a1f964d5561f174d62e59); pushed `2026-12-15T14:00:05Z`
- **pollen-robotics/microduck** `main` → [7ada5019dd13](https://github.com/pollen-robotics/microduck/commit/7ada5019dd130e936027dfdf7a367f7cc9b6bbac); pushed `2026-12-16T07:50:52Z`
- **pollen-robotics/microduck_rl** `develop` → [5cb94acc14fd](https://github.com/pollen-robotics/microduck_rl/commit/5cb94acc14fdaeca0e0e2b20e076b18761db0aaf); pushed `2026-12-15T18:52:07Z`
- **IronSpiderMan/MicroDuckModels** `main` → [f336dc0a984e](https://github.com/IronSpiderMan/MicroDuckModels/commit/f336dc0a984e8c7bf46e350cb541de54fe1bf9f8); pushed `2026-08-30T08:07:55Z`
- **fanhao375/microduck-replica** `master` → [fa53d8a20ea9](https://github.com/fanhao375/microduck-replica/commit/fa53d8a20ea96939d17b5bdba7d13dc0a22f58d0); pushed `2026-12-15T16:54:03Z`
- **joeynyc/awesome-microduck** `main` → [a312120082f1](https://github.com/joeynyc/awesome-microduck/commit/a312120082f1baa84b06b6cc286609f4affc9498); pushed `2026-12-12T20:51:32Z`
- **mujocolab/mjlab** `main` → [447b0edb9384](https://github.com/mujocolab/mjlab/commit/447b0edb93844cc6ea25ff1a0aab8dd8ee173730); pushed `2026-12-06T22:58:04Z`
- **leggedrobotics/rsl_rl** `main` → [026172b08124](https://github.com/leggedrobotics/rsl_rl/commit/026172b0812488f79a937e567e883195624e36ff); pushed `2026-12-14T16:42:24Z`

## Social feeds

No social feed is active. Configure `MICRODUCK_SOCIAL_FEED_URL` or edit `configs/intelligence-sources.json`.

## Review checklist

- Read upstream diffs before moving a pinned SHA.
- Run tests, the 64×5 smoke test and frozen evaluation in an isolated worktree.
- Do not treat a community commit or social post as verified hardware fact.
