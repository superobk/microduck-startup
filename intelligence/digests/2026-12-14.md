# Microduck Intelligence Digest

Generated: `2026-12-14T14:18:07Z`

The pinned reproduction baseline is not changed by this digest. Review upstream changes in a worktree before updating pins.

## New since previous snapshot

### superobk/microduck-startup

- Commit `e87f4429e235` [chore(intel): refresh Microduck sources \[skip ci\]](https://github.com/superobk/microduck-startup/commit/e87f4429e235247f4644d174ec881b578d180327)

### pollen-robotics/microduck

- Release [daemon 0.24.2-dev.2059.7be83b8 (snapshot/fetch-velstand-approach-2026-12-14)](https://github.com/pollen-robotics/microduck/releases/tag/daemon-dev-snapshot/fetch-velstand-approach-2026-12-14) (prerelease)
- Release [daemon 0.24.2-dev.2061.b5c7ce4 (revert-698-claude/console-video-freeze)](https://github.com/pollen-robotics/microduck/releases/tag/daemon-dev-revert-698-claude/console-video-freeze) (prerelease)
- Release [daemon 0.24.2-dev.2060.258add0 (main)](https://github.com/pollen-robotics/microduck/releases/tag/daemon-dev-main) (prerelease)
- Commit `258add0bb847` [Merge pull request #698 from pollen-robotics/claude/console-video-freeze](https://github.com/pollen-robotics/microduck/commit/258add0bb8478a2bab06c63c3174f25282b2d797)
- Commit `2f752440d6d1` [mediad: quiet MPP's per-bitrate-change log, and the docs say what the pipeline now does](https://github.com/pollen-robotics/microduck/commit/2f752440d6d17d3e528a152a7e1062beed36e706)
- Commit `9cfd052ea2ef` [console video: a lost packet heals in 2 s instead of a reconnect every 30 s](https://github.com/pollen-robotics/microduck/commit/9cfd052ea2ef9ad4a961038f06b5c0e16c644ea7)
- Commit `a7fd63a86b9c` [mediad: a deadlocked webrtcsink no longer stops the camera, and restarts mediad](https://github.com/pollen-robotics/microduck/commit/a7fd63a86b9c5107dda76cc877b12c1bb4cf5c30)
- PR #698 [Console video: stop the freeze-reconnect loop, and survive the webrtcsink deadlock](https://github.com/pollen-robotics/microduck/pull/698) — closed
- PR #700 [console: the planned footsteps drawn on the floor of the video](https://github.com/pollen-robotics/microduck/pull/700) — closed
- PR #687 [docs: a hardware page, the two NFC zones, 825 g](https://github.com/pollen-robotics/microduck/pull/687) — open
- PR #699 [fetch: the long walk on velstand, steered by planned footsteps; footsteps only place the feet](https://github.com/pollen-robotics/microduck/pull/699) — closed

### fanhao375/microduck-replica

- Commit `b56b5a04d6ec` [docs: track video footstep overlay 2056, OS channel builds and small-object labels](https://github.com/fanhao375/microduck-replica/commit/b56b5a04d6ec0cba142a37bbe31bc713dff26f68)
- Commit `b0c05941d3cd` [docs: track hybrid fetch build 2055, video backport and object prelabelling](https://github.com/fanhao375/microduck-replica/commit/b0c05941d3cd55af5dffaed97e72f0105011f4b6)
- Commit `e9fdae8314ba` [docs: track WebRTC freeze mitigation builds 2050 and 2051 and object review changes](https://github.com/fanhao375/microduck-replica/commit/e9fdae8314ba234573542b086e7415e137a9be57)
- Commit `ad7146767f7d` [docs: track first robot fetch snapshots, grasping integration and head IMU PR 682](https://github.com/fanhao375/microduck-replica/commit/ad7146767f7d5dc0f641a54d81f22a1a874af04f)
- Commit `5427d408f1de` [docs: add fan and J5 wiring photos and pin guidance to the installation PDF](https://github.com/fanhao375/microduck-replica/commit/5427d408f1de99223a8db5e6bf8c502ba0a2fb9a)
- Commit `90bdfb063e5b` [docs: track idle model reload in dev 2047 and same-version policy repair in PR 352](https://github.com/fanhao375/microduck-replica/commit/90bdfb063e5b7947311c4c93096a5cf5bb2becf5)
- Commit `ab8fec58d7cb` [docs: publish the 24-page MicroDuck installation guide and link it from README](https://github.com/fanhao375/microduck-replica/commit/ab8fec58d7cb7a743deb0ce5862e97543982d187)
- PR #82 [适用于 Cubie-A7Z 的音视频适配、动作优化、Studio交互升级、首次启动流程bug修复](https://github.com/fanhao375/microduck-replica/pull/82) — open

### mujocolab/mjlab

- PR #1400 [Build convex hulls for every variant's collision meshes](https://github.com/mujocolab/mjlab/pull/1400) — open

### leggedrobotics/rsl_rl

- Commit `d3adf7093556` [Normalize PPO advantages across learner ranks (#316)](https://github.com/leggedrobotics/rsl_rl/commit/d3adf70935564ceba1538fb2b0f9145f2486fbf8)
- Commit `ccac86aa1804` [Record observations before stepping the environment (#315)](https://github.com/leggedrobotics/rsl_rl/commit/ccac86aa180407a8dbeca25eaf0371a2c5ca8f3e)
- Commit `dd6e96a0c6b6` [Average episode extras with one device sync (#317)](https://github.com/leggedrobotics/rsl_rl/commit/dd6e96a0c6b6f5796021898cf60dd0009a317a9a)
- PR #315 [Record observations before stepping the environment](https://github.com/leggedrobotics/rsl_rl/pull/315) — closed

## Repository heads

- **superobk/microduck-startup** `main` → [e87f4429e235](https://github.com/superobk/microduck-startup/commit/e87f4429e235247f4644d174ec881b578d180327); pushed `2026-12-13T21:46:20Z`
- **pollen-robotics/microduck** `main` → [258add0bb847](https://github.com/pollen-robotics/microduck/commit/258add0bb8478a2bab06c63c3174f25282b2d797); pushed `2026-12-14T13:54:46Z`
- **pollen-robotics/microduck_rl** `develop` → [5cb94acc14fd](https://github.com/pollen-robotics/microduck_rl/commit/5cb94acc14fdaeca0e0e2b20e076b18761db0aaf); pushed `2026-12-14T13:41:16Z`
- **IronSpiderMan/MicroDuckModels** `main` → [f336dc0a984e](https://github.com/IronSpiderMan/MicroDuckModels/commit/f336dc0a984e8c7bf46e350cb541de54fe1bf9f8); pushed `2026-08-30T08:07:55Z`
- **fanhao375/microduck-replica** `master` → [b56b5a04d6ec](https://github.com/fanhao375/microduck-replica/commit/b56b5a04d6ec0cba142a37bbe31bc713dff26f68); pushed `2026-12-14T12:03:55Z`
- **joeynyc/awesome-microduck** `main` → [a312120082f1](https://github.com/joeynyc/awesome-microduck/commit/a312120082f1baa84b06b6cc286609f4affc9498); pushed `2026-12-12T20:51:32Z`
- **mujocolab/mjlab** `main` → [447b0edb9384](https://github.com/mujocolab/mjlab/commit/447b0edb93844cc6ea25ff1a0aab8dd8ee173730); pushed `2026-12-06T22:58:04Z`
- **leggedrobotics/rsl_rl** `main` → [d3adf7093556](https://github.com/leggedrobotics/rsl_rl/commit/d3adf70935564ceba1538fb2b0f9145f2486fbf8); pushed `2026-12-14T13:02:34Z`

## Social feeds

No social feed is active. Configure `MICRODUCK_SOCIAL_FEED_URL` or edit `configs/intelligence-sources.json`.

## Review checklist

- Read upstream diffs before moving a pinned SHA.
- Run tests, the 64×5 smoke test and frozen evaluation in an isolated worktree.
- Do not treat a community commit or social post as verified hardware fact.
