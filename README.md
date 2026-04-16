# rustpbx-cross-images

Prebuilt `cross-rs` images for `rustpbx`.

Images published by this repository:

- `ghcr.io/yeoleobun/rustpbx-cross-aarch64:latest`
- `ghcr.io/yeoleobun/rustpbx-cross-x86_64:latest`

These images are meant to be consumed from `Cross.toml` so normal application CI does not rebuild custom `cross` images or re-run large `apt-get` installs on every workflow run.
