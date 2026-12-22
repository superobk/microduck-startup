# Microduck Intelligence Digest

Generated: `2026-12-22T00:41:46Z`

The pinned reproduction baseline is not changed by this digest. Review upstream changes in a worktree before updating pins.

## New since previous snapshot

### superobk/microduck-startup

- Commit `ed37305733ef` [chore(intel): refresh Microduck sources \[skip ci\]](https://github.com/superobk/microduck-startup/commit/ed37305733ef509f752ffd8e110f967168ee64f2)

### pollen-robotics/microduck

- PR #370 [fix(robotd): complete twist stops with a zero command](https://github.com/pollen-robotics/microduck/pull/370) — open
- PR #538 [duck-sim: preserve scene paths when launching the body](https://github.com/pollen-robotics/microduck/pull/538) — closed
- PR #537 [spaces: preserve control replies across HTTP chunks](https://github.com/pollen-robotics/microduck/pull/537) — closed
- PR #536 [duck-sim: match shutdown paths literally](https://github.com/pollen-robotics/microduck/pull/536) — closed

### pollen-robotics/microduck_rl

- PR #90 [docs: add training and simulation troubleshooting](https://github.com/pollen-robotics/microduck_rl/pull/90) — closed
- PR #82 [Fix shared rough-terrain configs and walking curriculum](https://github.com/pollen-robotics/microduck_rl/pull/82) — closed

### mujocolab/mjlab

- Commit `ae75db637059` [fix(rl): don't bootstrap terminated episodes at the time limit (#1385)](https://github.com/mujocolab/mjlab/commit/ae75db6370598b3ad5aa289bf290ca93e53c4d4f)
- Commit `4a7b2759ab24` [Stop partial resets from adding tracking error to other envs' metrics (#1310)](https://github.com/mujocolab/mjlab/commit/4a7b2759ab2432d8345a96e7f7b5ebd1a9a3ff6a)
- Commit `2c0e877acbfa` [Reject tactile rays that run parallel to a hull face outside the hull (#1375)](https://github.com/mujocolab/mjlab/commit/2c0e877acbfa76f9f689bf9e522352c4a067eab1)
- Commit `c2777a147fed` [Add an option to capture true terminal observations under auto-reset. (#1030)](https://github.com/mujocolab/mjlab/commit/c2777a147fed84c48c07eb22e01e7990ea9b61c8)
- Commit `363515db9108` [Merge pull request #1407 from mujocolab/yunyv-fixes](https://github.com/mujocolab/mjlab/commit/363515db91081bd9a02234591dee7f0ef4eda90f)
- Commit `dce39051f1cd` [Fall back to CPU in train when no CUDA GPU is found (#1392)](https://github.com/mujocolab/mjlab/commit/dce39051f1cd5a373f26025b7c80bcb39b7022de)
- Commit `35a1dde7837b` [Read position components without constructing full poses (#1289)](https://github.com/mujocolab/mjlab/commit/35a1dde7837b68ee65a3a114962439fbe20c877a)
- Commit `4db4ac19f5f3` [Tidy imports after merging.](https://github.com/mujocolab/mjlab/commit/4db4ac19f5f3bc44edd7b650c7aab16a924692dd)
- PR #1385 [Fix RSL-RL bootstrapping at simultaneous termination and timeout](https://github.com/mujocolab/mjlab/pull/1385) — closed
- PR #1310 [Stop partial resets from adding tracking error to other envs' metrics](https://github.com/mujocolab/mjlab/pull/1310) — closed
- PR #1375 [Reject tactile rays that run parallel to a hull face outside the hull](https://github.com/mujocolab/mjlab/pull/1375) — closed
- PR #1382 [Preserve endpoints and small rotations in pose interpolation](https://github.com/mujocolab/mjlab/pull/1382) — open
- PR #1381 [Support tuple environment IDs in observation buffers](https://github.com/mujocolab/mjlab/pull/1381) — open

### leggedrobotics/rsl_rl

- PR #321 [Merge main into extras for CUDA graph PPO](https://github.com/leggedrobotics/rsl_rl/pull/321) — open

## Repository heads

- **superobk/microduck-startup** `main` → [ed37305733ef](https://github.com/superobk/microduck-startup/commit/ed37305733ef509f752ffd8e110f967168ee64f2); pushed `2026-12-21T15:34:36Z`
- **pollen-robotics/microduck** `main` → [40f02ee9a4d2](https://github.com/pollen-robotics/microduck/commit/40f02ee9a4d21d5dd97a4194ff83a688341cf137); pushed `2026-12-21T15:46:21Z`
- **pollen-robotics/microduck_rl** `develop` → [5cb94acc14fd](https://github.com/pollen-robotics/microduck_rl/commit/5cb94acc14fdaeca0e0e2b20e076b18761db0aaf); pushed `2026-12-16T09:07:27Z`
- **IronSpiderMan/MicroDuckModels** `main` → [f336dc0a984e](https://github.com/IronSpiderMan/MicroDuckModels/commit/f336dc0a984e8c7bf46e350cb541de54fe1bf9f8); pushed `2026-08-30T08:07:55Z`
- **fanhao375/microduck-replica** `master` → [213d7f85cb68](https://github.com/fanhao375/microduck-replica/commit/213d7f85cb684be29f87376edb730fcd2e6c8d38); pushed `2026-12-21T12:15:08Z`
- **joeynyc/awesome-microduck** `main` → [a312120082f1](https://github.com/joeynyc/awesome-microduck/commit/a312120082f1baa84b06b6cc286609f4affc9498); pushed `2026-12-12T20:51:32Z`
- **mujocolab/mjlab** `main` → [ae75db637059](https://github.com/mujocolab/mjlab/commit/ae75db6370598b3ad5aa289bf290ca93e53c4d4f); pushed `2026-12-22T00:41:02Z`
- **leggedrobotics/rsl_rl** `main` → [026172b08124](https://github.com/leggedrobotics/rsl_rl/commit/026172b0812488f79a937e567e883195624e36ff); pushed `2026-12-14T16:42:24Z`

## Social feeds

No social feed is active. Configure `MICRODUCK_SOCIAL_FEED_URL` or edit `configs/intelligence-sources.json`.

## Review checklist

- Read upstream diffs before moving a pinned SHA.
- Run tests, the 64×5 smoke test and frozen evaluation in an isolated worktree.
- Do not treat a community commit or social post as verified hardware fact.
