# Microduck Intelligence Digest

Generated: `2027-01-02T18:28:19Z`

The pinned reproduction baseline is not changed by this digest. Review upstream changes in a worktree before updating pins.

## New since previous snapshot

### superobk/microduck-startup

- Commit `cde9edbdeaf2` [chore(intel): refresh Microduck sources \[skip ci\]](https://github.com/superobk/microduck-startup/commit/cde9edbdeaf2f7fb5fc3fa6ff08d89d2fc429c1a)

### pollen-robotics/microduck

- PR #758 [robotd: surface held body pose, refuse blocked robot.move, and release on disconnect](https://github.com/pollen-robotics/microduck/pull/758) — open
- PR #757 [robotctl: probe the writable user layer instead of /etc/robot/robotd.toml](https://github.com/pollen-robotics/microduck/pull/757) — open

### fanhao375/microduck-replica

- Commit `23d493d7dcef` [docs: 在英俄文采购清单中标明飞特舵机套装和作者店铺](https://github.com/fanhao375/microduck-replica/commit/23d493d7dcef1c547f4d61ba818bbc45fae04c71)
- Commit `ca5dc7bed21e` [docs: 在鸭友的项目中收录 MicroDuck ToF 避障在线演示](https://github.com/fanhao375/microduck-replica/commit/ca5dc7bed21e645fc2716f26f549dc31e4aa19c4)
- Commit `6d5603416da1` [docs: 跟踪上游身体姿势占用与只读系统配置提案 #758、#757](https://github.com/fanhao375/microduck-replica/commit/6d5603416da1d14d54227e55a1342c7e96286c83)
- PR #103 [fix(training): support Windows terminal input in infer_policy.py](https://github.com/fanhao375/microduck-replica/pull/103) — open

### mujocolab/mjlab

- PR #1454 [Fix angular velocity penalty for multiple selected bodies](https://github.com/mujocolab/mjlab/pull/1454) — open
- PR #1453 [Respect input dtype in NoiseCfg cache and fuse scalar noise sampling](https://github.com/mujocolab/mjlab/pull/1453) — open
- PR #1452 [Invalidate Viser ghost meshes on geom changes and sync per-instance opacities](https://github.com/mujocolab/mjlab/pull/1452) — open
- PR #1451 [Respect physical sensor intrinsics in pinhole ray patterns and remove yaw sync](https://github.com/mujocolab/mjlab/pull/1451) — open
- PR #1450 [Respect asset_cfg subset in string-keyed DR and remove meshgrid overhead](https://github.com/mujocolab/mjlab/pull/1450) — open

### leggedrobotics/rsl_rl

- PR #349 [Clamp Gaussian and heteroscedastic std bounds to dtype limits](https://github.com/leggedrobotics/rsl_rl/pull/349) — open
- PR #351 [Move rewards, dones, and selected obs to self.device in SAC.process_env_step](https://github.com/leggedrobotics/rsl_rl/pull/351) — open
- PR #350 [Preserve source device for RNN submodules in _TorchGRUModel](https://github.com/leggedrobotics/rsl_rl/pull/350) — open
- PR #348 [Skip redundant single-group torch.cat in MLPModel and RND](https://github.com/leggedrobotics/rsl_rl/pull/348) — open
- PR #347 [Optimize unpad_trajectories forward gather and backward scatter](https://github.com/leggedrobotics/rsl_rl/pull/347) — open

## Repository heads

- **superobk/microduck-startup** `main` → [cde9edbdeaf2](https://github.com/superobk/microduck-startup/commit/cde9edbdeaf2f7fb5fc3fa6ff08d89d2fc429c1a); pushed `2027-01-02T06:33:12Z`
- **pollen-robotics/microduck** `main` → [40f02ee9a4d2](https://github.com/pollen-robotics/microduck/commit/40f02ee9a4d21d5dd97a4194ff83a688341cf137); pushed `2026-12-31T18:50:04Z`
- **pollen-robotics/microduck_rl** `develop` → [5cb94acc14fd](https://github.com/pollen-robotics/microduck_rl/commit/5cb94acc14fdaeca0e0e2b20e076b18761db0aaf); pushed `2026-12-16T09:07:27Z`
- **IronSpiderMan/MicroDuckModels** `main` → [f336dc0a984e](https://github.com/IronSpiderMan/MicroDuckModels/commit/f336dc0a984e8c7bf46e350cb541de54fe1bf9f8); pushed `2026-08-30T08:07:55Z`
- **fanhao375/microduck-replica** `master` → [23d493d7dcef](https://github.com/fanhao375/microduck-replica/commit/23d493d7dcef1c547f4d61ba818bbc45fae04c71); pushed `2027-01-02T16:40:06Z`
- **joeynyc/awesome-microduck** `main` → [14e85d2556cd](https://github.com/joeynyc/awesome-microduck/commit/14e85d2556cdf168f8898564eab9982db53f1ce8); pushed `2026-12-29T07:43:52Z`
- **mujocolab/mjlab** `main` → [ee7df0329cac](https://github.com/mujocolab/mjlab/commit/ee7df0329cac999e9dec69415ee2346151fc9be9); pushed `2026-12-22T03:22:53Z`
- **leggedrobotics/rsl_rl** `main` → [026172b08124](https://github.com/leggedrobotics/rsl_rl/commit/026172b0812488f79a937e567e883195624e36ff); pushed `2026-12-14T16:42:24Z`

## Social feeds

No social feed is active. Configure `MICRODUCK_SOCIAL_FEED_URL` or edit `configs/intelligence-sources.json`.

## Review checklist

- Read upstream diffs before moving a pinned SHA.
- Run tests, the 64×5 smoke test and frozen evaluation in an isolated worktree.
- Do not treat a community commit or social post as verified hardware fact.
