# waku

tiling window manager for android (x86_64 / aarch64) written in rust

### goals

- **lightweight** -- minimal ram & cpu overhead
- **native** -- zero bloat, built for x86_64 and aarch64 android
- **keyboard-driven** -- desktop-style tiling and workspaces on mobile/x86

### build

```sh
cargo ndk -t arm64-v8a -t x86_64 build --release
```
