1) Update version (remove `-dev`) in `Cargo.toml`
1) Update version to the same in `addon/config.yaml`
1) `cargo build` (updates `Cargo.lock`)
1) Add date to latest header in `CHANGELOG.md`
1) Copy `CHANGELOG.md` to `addon/`
1) Commit/push - add tag/make new release on Github
1) Start new `-dev` version in `Cargo.toml` (possibly at next commit after release)