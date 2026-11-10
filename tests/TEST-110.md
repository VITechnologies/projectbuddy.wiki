# TEST-110

## Stimulus

Generate from a clean pinned checkout whose TOML declares one packed-library target, explicit LabVIEW year and bitness, and exact VIPM versions. Require `artifactPath` to be a file path formed from the PPL `Bld_localDestDir` and the matching `Destination[0].destName` / `TgtF_targetfileName`. Repeat with unchanged inputs, a different selected target, an untracked or modified manifest, modified XML, an escaping or symlinked path, a missing build specification, missing or mismatched output metadata, an existing output directory, an unsupported runtime or dependency constraint, an unavailable Ollama endpoint, a redirect, a malformed review, and a rejecting model. Apply existing pipeline schema and registration validators to the generated pair, and inspect all report digests independently. Use a public pinned organization project as the real adoption case without mutating its source or registering it.

## Required observation

Successful generation produces source-derived TOML and pipeline JSON with cleanup disabled and a concrete `.lvlibp` artifact-file path, an evidence report binding the input revision and file/output hashes, and the local model's structured review. Deterministic rejection cannot be overturned by the model. Every incomplete or failed check keeps configuration validity false; existing outputs and inspected sources are preserved. Repeated deterministic inputs produce identical configuration bytes. A positive review plus passing schema checks can establish configuration validity only; native-build proof remains false until a separately observed Windows build. No source command, workflow dispatch, registration write, or cleanup is executed.
