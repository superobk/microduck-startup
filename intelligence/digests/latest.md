# Microduck Intelligence Digest

Generated: `2027-01-02T06:32:51Z`

The pinned reproduction baseline is not changed by this digest. Review upstream changes in a worktree before updating pins.

## New since previous snapshot

### superobk/microduck-startup

- Commit `ada1f329ae49` [chore(intel): refresh Microduck sources \[skip ci\]](https://github.com/superobk/microduck-startup/commit/ada1f329ae49885cacc53b4884e03eb5ea423c87)

### fanhao375/microduck-replica

- Release [Microduck Studio 2027.1.2 · 瑞莎 ZERO 3W 1104 · 四项 v12 原厂模型更新与恢复](https://github.com/fanhao375/microduck-replica/releases/tag/microduck-software-v2027.1.2)
- Commit `e58b777e9d2d` [docs: 跟踪 1104 正式软件 2027.1.2 与四项 v12 模型的旧卡升级范围](https://github.com/fanhao375/microduck-replica/commit/e58b777e9d2d2c3c52ba4ceac586f1b59dc7e122)
- Commit `8ac2aad2da6a` [docs(1104): link Studio 2027.1.2 and the refreshed image with four v12 models](https://github.com/fanhao375/microduck-replica/commit/8ac2aad2da6ae7aa9129048ab7690edffd3c6ff4)
- Commit `37e763fa8fa0` [docs(1104): explain the conditional 2027.1.2 model update in image release notes](https://github.com/fanhao375/microduck-replica/commit/37e763fa8fa022f46e4d2864481d94fb1c541e0b)
- Commit `a6053ed970c5` [feat(1104): migrate four stock v12 motion models on idle cards with rollback](https://github.com/fanhao375/microduck-replica/commit/a6053ed970c553868337dd9bf6f18ea9cb1e5c04)

### mujocolab/mjlab

- PR #1445 [Validate primitive geom types in dr.geom_size before writing](https://github.com/mujocolab/mjlab/pull/1445) — open
- PR #1444 [Slice device-normalized action buffer when routing to action terms](https://github.com/mujocolab/mjlab/pull/1444) — open
- PR #1443 [Avoid dividing by dt when recording unscaled step rewards](https://github.com/mujocolab/mjlab/pull/1443) — open
- PR #1442 [Validate int and tuple parameters in UniformNoiseCfg and GaussianNoiseCfg](https://github.com/mujocolab/mjlab/pull/1442) — open
- PR #1441 [Guard MujocoNativeDebugVisualizer against maxgeom overflow](https://github.com/mujocolab/mjlab/pull/1441) — open

### leggedrobotics/rsl_rl

- PR #344 [fix: avoid mutating ReplayBuffer.num_slots before validating min_steps_per_env](https://github.com/leggedrobotics/rsl_rl/pull/344) — open
- PR #343 [fix: avoid saving the final checkpoint twice in OnPolicyRunner.learn](https://github.com/leggedrobotics/rsl_rl/pull/343) — open
- PR #342 [fix: close TensorBoard writers in Logger and external log writers](https://github.com/leggedrobotics/rsl_rl/pull/342) — open
- PR #341 [fix: refresh student distribution statistics before logging mean policy std](https://github.com/leggedrobotics/rsl_rl/pull/341) — open
- PR #340 [fix: compute Beta distribution parameters in float32 for low-precision inputs](https://github.com/leggedrobotics/rsl_rl/pull/340) — open

## Repository heads

- **superobk/microduck-startup** `main` → [ada1f329ae49](https://github.com/superobk/microduck-startup/commit/ada1f329ae49885cacc53b4884e03eb5ea423c87); pushed `2027-01-01T19:56:11Z`
- **pollen-robotics/microduck** `main` → [40f02ee9a4d2](https://github.com/pollen-robotics/microduck/commit/40f02ee9a4d21d5dd97a4194ff83a688341cf137); pushed `2026-12-31T18:50:04Z`
- **pollen-robotics/microduck_rl** `develop` → [5cb94acc14fd](https://github.com/pollen-robotics/microduck_rl/commit/5cb94acc14fdaeca0e0e2b20e076b18761db0aaf); pushed `2026-12-16T09:07:27Z`
- **IronSpiderMan/MicroDuckModels** `main` → [f336dc0a984e](https://github.com/IronSpiderMan/MicroDuckModels/commit/f336dc0a984e8c7bf46e350cb541de54fe1bf9f8); pushed `2026-08-30T08:07:55Z`
- **fanhao375/microduck-replica** `master` → [e58b777e9d2d](https://github.com/fanhao375/microduck-replica/commit/e58b777e9d2d2c3c52ba4ceac586f1b59dc7e122); pushed `2027-01-02T03:43:53Z`
- **joeynyc/awesome-microduck** `main` → [14e85d2556cd](https://github.com/joeynyc/awesome-microduck/commit/14e85d2556cdf168f8898564eab9982db53f1ce8); pushed `2026-12-29T07:43:52Z`
- **mujocolab/mjlab** `main` → [ee7df0329cac](https://github.com/mujocolab/mjlab/commit/ee7df0329cac999e9dec69415ee2346151fc9be9); pushed `2026-12-22T03:22:53Z`
- **leggedrobotics/rsl_rl** `main` → [026172b08124](https://github.com/leggedrobotics/rsl_rl/commit/026172b0812488f79a937e567e883195624e36ff); pushed `2026-12-14T16:42:24Z`

## Social feeds

No social feed is active. Configure `MICRODUCK_SOCIAL_FEED_URL` or edit `configs/intelligence-sources.json`.

## Review checklist

- Read upstream diffs before moving a pinned SHA.
- Run tests, the 64×5 smoke test and frozen evaluation in an isolated worktree.
- Do not treat a community commit or social post as verified hardware fact.
