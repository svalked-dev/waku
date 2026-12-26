# waku

lightweight tiling window manager for linux (x86_64) written in rust

### features

- **low overhead** -- minimal ram & cpu usage
- **keyboard-driven** -- fast window tiling, workspaces, and clean keybinds
- **pure rust** -- built from scratch without heavy dependencies

### build

```sh
git clone https://github.com
cd waku
cargo build --release
```

### usage

run directly from tty or `.xinitrc`:

```sh
exec ./target/release/waku
```
