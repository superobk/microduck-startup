# Microduck Intelligence Digest

Generated: `2026-12-08T02:09:02Z`

The pinned reproduction baseline is not changed by this digest. Review upstream changes in a worktree before updating pins.

## New since previous snapshot

### superobk/microduck-startup

- Commit `4796678af899` [chore(intel): refresh Microduck sources \[skip ci\]](https://github.com/superobk/microduck-startup/commit/4796678af899a1b38f4bc0b404653f4f19ace45f)

### pollen-robotics/microduck

- Release [daemon 0.23.2-dev.1983.fbbf076 (rga-detect)](https://github.com/pollen-robotics/microduck/releases/tag/daemon-dev-rga-detect) (prerelease)
- Release [daemon 0.23.2-dev.1989.7e967da (main)](https://github.com/pollen-robotics/microduck/releases/tag/daemon-dev-main) (prerelease)
- Commit `7e967daa14c9` [Merge pull request #670 from pollen-robotics/readme-telemetry](https://github.com/pollen-robotics/microduck/commit/7e967daa14c9047863789364c41c684237f9e910)
- Commit `79921e5e51e3` [README: say what telemetry sends and how to turn it off](https://github.com/pollen-robotics/microduck/commit/79921e5e51e39dc886bd4b9c8a3a0479f18f0e64)
- Commit `6c254d0f282b` [Merge pull request #659 from nmnhut0208/agent/tb150f5ca](https://github.com/pollen-robotics/microduck/commit/6c254d0f282b14462edf2ccc29b1935174251e03)
- Commit `7ea73231ded6` [robotctl monitor: keep the pad gaps as Durations](https://github.com/pollen-robotics/microduck/commit/7ea73231ded66baf5bbdde41259f223468e85f41)
- Commit `2566b5ca9a0b` [Merge pull request #661 from pollen-robotics/bumblebee/docs-1577686336628850811](https://github.com/pollen-robotics/microduck/commit/2566b5ca9a0b9f836e18e4e7d2457399a46dd958)
- Commit `9792b10110f5` [Merge pull request #669 from pollen-robotics/macos-host-build](https://github.com/pollen-robotics/microduck/commit/9792b10110f5e19cb8f6afed79a944da163c36bd)
- Commit `ae38a431c01d` [Build the workspace on macOS again, and check it in CI](https://github.com/pollen-robotics/microduck/commit/ae38a431c01d6ef0f1bdc04171b45f7b99fb3c28)
- PR #670 [README: say what telemetry sends and how to turn it off](https://github.com/pollen-robotics/microduck/pull/670) — closed
- PR #659 [robotctl monitor: rate the pad from gaps as measured, not cut to whole ms](https://github.com/pollen-robotics/microduck/pull/659) — closed
- PR #661 [Docs: the duck picks things up with its beak, said in plain words](https://github.com/pollen-robotics/microduck/pull/661) — closed
- PR #669 [Build the workspace on macOS again, and check it in CI](https://github.com/pollen-robotics/microduck/pull/669) — closed

### fanhao375/microduck-replica

- Commit `38884429e66c` [docs: track pending stop PR source sync](https://github.com/fanhao375/microduck-replica/commit/38884429e66cfc350d4ff5722b51a2b4ae741b50)
- Commit `aacb35442095` [docs: track upstream telemetry disclosure](https://github.com/fanhao375/microduck-replica/commit/aacb3544209563dd48088408cf6f6bbc1237e528)
- Commit `7158f1e6f857` [docs: track main fixes and experimental NPU detector](https://github.com/fanhao375/microduck-replica/commit/7158f1e6f857df88f5aa9a98f7043a2c45903ad5)
- Commit `7e058c668590` [docs: track accepted OS changes and aligned development channels](https://github.com/fanhao375/microduck-replica/commit/7e058c668590eb4062c108aa7bf888bda58c7a2f)
- Commit `7f222ccb7ad6` [docs: track OS media dependency proposal and review approval](https://github.com/fanhao375/microduck-replica/commit/7f222ccb7ad64edfe4c26912e52cf0d3cebf0de2)

### mujocolab/mjlab

- PR #1393 [Give each task variant its own experiment directory](https://github.com/mujocolab/mjlab/pull/1393) — open
- PR #1392 [Fall back to CPU in train when no CUDA GPU is found](https://github.com/mujocolab/mjlab/pull/1392) — open

### leggedrobotics/rsl_rl

- Release [v6.1.0](https://github.com/leggedrobotics/rsl_rl/releases/tag/v6.1.0)
- Commit `ed2364882dca` [Bump version to 6.1.0](https://github.com/leggedrobotics/rsl_rl/commit/ed2364882dca70728ac678d431f50b57460b2569)
- Commit `f4b3db335edf` [Return only the ONNX outputs from the GRU ONNX model (#270)](https://github.com/leggedrobotics/rsl_rl/commit/f4b3db335edfe22d03a88b1d8e26c4e4da9a62a3)
- Commit `c8f786db43c6` [Preserve recurrent state dtype in TorchScript exports (#261)](https://github.com/leggedrobotics/rsl_rl/commit/c8f786db43c6fa93ce1414c2a129e3d49cf67dba)
- Commit `b02d8e690d4b` [Add iteration callbacks to the on-policy runner (#306)](https://github.com/leggedrobotics/rsl_rl/commit/b02d8e690d4b37c8ee503a8cbc17ded2c9c6e539)
- Commit `ca9fa4eb3b1f` [Exclude zero-padded steps from the RND loss for recurrent models (#314)](https://github.com/leggedrobotics/rsl_rl/commit/ca9fa4eb3b1f92e474c4d05d447e84a86295e119)
- Commit `d84872f7d2a0` [Continue after the last completed iteration when resuming instead of re-running it (#313)](https://github.com/leggedrobotics/rsl_rl/commit/d84872f7d2a01f7c21ea52c7f8cd5fd5d3b7c400)
- Commit `84087ee92b4b` [Scale RND weight schedule final_value by step_dt (#312)](https://github.com/leggedrobotics/rsl_rl/commit/84087ee92b4b77e75493973bb15ff48e83d4051c)
- Commit `b720866c05a2` [Log environment images to the logging writers (#278)](https://github.com/leggedrobotics/rsl_rl/commit/b720866c05a23cd2a1d3227dffc5ddeff8a230d6)
- PR #315 [Record observations before stepping the environment](https://github.com/leggedrobotics/rsl_rl/pull/315) — open
- PR #270 [Return only the ONNX outputs from the GRU ONNX model](https://github.com/leggedrobotics/rsl_rl/pull/270) — closed
- PR #261 [fix: preserve recurrent state dtype in TorchScript exports](https://github.com/leggedrobotics/rsl_rl/pull/261) — closed
- PR #275 [Add a TensorRT backend to the ExecuTorch export](https://github.com/leggedrobotics/rsl_rl/pull/275) — open

## Repository heads

- **superobk/microduck-startup** `main` → [4796678af899](https://github.com/superobk/microduck-startup/commit/4796678af899a1b38f4bc0b404653f4f19ace45f); pushed `2026-12-07T08:23:09Z`
- **pollen-robotics/microduck** `main` → [7e967daa14c9](https://github.com/pollen-robotics/microduck/commit/7e967daa14c9047863789364c41c684237f9e910); pushed `2026-12-07T15:39:42Z`
- **pollen-robotics/microduck_rl** `develop` → [29fe1f1a50ba](https://github.com/pollen-robotics/microduck_rl/commit/29fe1f1a50ba2f05f196c3979da8b42622413d21); pushed `2026-12-07T11:32:23Z`
- **IronSpiderMan/MicroDuckModels** `main` → [f336dc0a984e](https://github.com/IronSpiderMan/MicroDuckModels/commit/f336dc0a984e8c7bf46e350cb541de54fe1bf9f8); pushed `2026-08-30T08:07:55Z`
- **fanhao375/microduck-replica** `master` → [38884429e66c](https://github.com/fanhao375/microduck-replica/commit/38884429e66cfc350d4ff5722b51a2b4ae741b50); pushed `2026-12-07T17:14:23Z`
- **joeynyc/awesome-microduck** `main` → [8dee45eb0ff4](https://github.com/joeynyc/awesome-microduck/commit/8dee45eb0ff432c5a8db9fce2345b04338f8d418); pushed `2026-12-04T12:58:58Z`
- **mujocolab/mjlab** `main` → [447b0edb9384](https://github.com/mujocolab/mjlab/commit/447b0edb93844cc6ea25ff1a0aab8dd8ee173730); pushed `2026-12-06T22:58:04Z`
- **leggedrobotics/rsl_rl** `main` → [ed2364882dca](https://github.com/leggedrobotics/rsl_rl/commit/ed2364882dca70728ac678d431f50b57460b2569); pushed `2026-12-07T18:43:26Z`

## Social feeds

No social feed is active. Configure `MICRODUCK_SOCIAL_FEED_URL` or edit `configs/intelligence-sources.json`.

## Review checklist

- Read upstream diffs before moving a pinned SHA.
- Run tests, the 64×5 smoke test and frozen evaluation in an isolated worktree.
- Do not treat a community commit or social post as verified hardware fact.
