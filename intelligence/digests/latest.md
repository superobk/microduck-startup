# Microduck Intelligence Digest

Generated: `2026-12-20T21:40:13Z`

The pinned reproduction baseline is not changed by this digest. Review upstream changes in a worktree before updating pins.

## New since previous snapshot

### superobk/microduck-startup

- Commit `765025765f02` [chore(intel): refresh Microduck sources \[skip ci\]](https://github.com/superobk/microduck-startup/commit/765025765f02719f70ab288dcb620e4112521920)

### fanhao375/microduck-replica

- Release [Microduck Studio 2026.12.20 · 1104 公版](https://github.com/fanhao375/microduck-replica/releases/tag/microduck-software-v2026.12.20)
- Commit `a07b150afb0c` [docs: track public fetch model metadata and the 2026.12.20 Studio and 1104 release](https://github.com/fanhao375/microduck-replica/commit/a07b150afb0c38010ba1e5b1a3a70aee756fa42d)
- Commit `d0ab9f0b34fd` [Use verified Wii controls in pairing guidance and avoid guessing emergency buttons](https://github.com/fanhao375/microduck-replica/commit/d0ab9f0b34fd9284665e60a330541cffdbedee73)
- Commit `cbd2b8ae5c7f` [Guard IMU verification against stale drafts across read failures and restarts](https://github.com/fanhao375/microduck-replica/commit/cbd2b8ae5c7fb5560d4d811e39244120a37adad8)
- Commit `9d21938bf390` [Show neutral pad guidance until the Wii adapter and mapping are verified](https://github.com/fanhao375/microduck-replica/commit/9d21938bf39009d690e56ec61fef6ebeaf2aa3a6)
- Commit `e1cefd5e8fa5` [Discard superseded IMU drafts on readback and block reuse after cleanup errors](https://github.com/fanhao375/microduck-replica/commit/e1cefd5e8fa5672cc013806b8701f07acf6b7d5c)
- Commit `60cbab34bf36` [Invalidate old sessions even when a password change loses the session file update](https://github.com/fanhao375/microduck-replica/commit/60cbab34bf3629bc81b37e8196b203bc356d23b5)
- Commit `05283319d441` [Exercise offline SDIO checks with the selected Bash and LF board fixtures on Windows](https://github.com/fanhao375/microduck-replica/commit/05283319d44149250f8a284a8089d03d01078b9d)
- Commit `d0000266316f` [Link reviewed driver sources from 1104 notes using the software build manifest](https://github.com/fanhao375/microduck-replica/commit/d0000266316f04c8186d9fb6e24cadc12630701b)
- PR #93 [docs: 补充旧版1104在线更新故障排查及真机验证](https://github.com/fanhao375/microduck-replica/pull/93) — open
- PR #85 [fix(image): update Radxa ZERO 3W SDIO driver for Wi-Fi reconnection after power loss](https://github.com/fanhao375/microduck-replica/pull/85) — closed

### mujocolab/mjlab

- PR #1405 [Report zero for last and max metrics when resetting before the first step](https://github.com/mujocolab/mjlab/pull/1405) — open

### leggedrobotics/rsl_rl

- PR #320 [Preserve nested TensorDict observations in recurrent rollouts](https://github.com/leggedrobotics/rsl_rl/pull/320) — open

## Repository heads

- **superobk/microduck-startup** `main` → [765025765f02](https://github.com/superobk/microduck-startup/commit/765025765f02719f70ab288dcb620e4112521920); pushed `2026-12-20T12:27:10Z`
- **pollen-robotics/microduck** `main` → [73e7e31dc125](https://github.com/pollen-robotics/microduck/commit/73e7e31dc125d616ba00f10799683a1272535f7b); pushed `2026-12-18T19:20:42Z`
- **pollen-robotics/microduck_rl** `develop` → [5cb94acc14fd](https://github.com/pollen-robotics/microduck_rl/commit/5cb94acc14fdaeca0e0e2b20e076b18761db0aaf); pushed `2026-12-16T09:07:27Z`
- **IronSpiderMan/MicroDuckModels** `main` → [f336dc0a984e](https://github.com/IronSpiderMan/MicroDuckModels/commit/f336dc0a984e8c7bf46e350cb541de54fe1bf9f8); pushed `2026-08-30T08:07:55Z`
- **fanhao375/microduck-replica** `master` → [a07b150afb0c](https://github.com/fanhao375/microduck-replica/commit/a07b150afb0c38010ba1e5b1a3a70aee756fa42d); pushed `2026-12-20T15:00:16Z`
- **joeynyc/awesome-microduck** `main` → [a312120082f1](https://github.com/joeynyc/awesome-microduck/commit/a312120082f1baa84b06b6cc286609f4affc9498); pushed `2026-12-12T20:51:32Z`
- **mujocolab/mjlab** `main` → [447b0edb9384](https://github.com/mujocolab/mjlab/commit/447b0edb93844cc6ea25ff1a0aab8dd8ee173730); pushed `2026-12-06T22:58:04Z`
- **leggedrobotics/rsl_rl** `main` → [026172b08124](https://github.com/leggedrobotics/rsl_rl/commit/026172b0812488f79a937e567e883195624e36ff); pushed `2026-12-14T16:42:24Z`

## Social feeds

No social feed is active. Configure `MICRODUCK_SOCIAL_FEED_URL` or edit `configs/intelligence-sources.json`.

## Review checklist

- Read upstream diffs before moving a pinned SHA.
- Run tests, the 64×5 smoke test and frozen evaluation in an isolated worktree.
- Do not treat a community commit or social post as verified hardware fact.
