 <div align="center">

# `6f266fdc1baf2e37`

`/home/dubina` · GNU/Linux

**Gentoo Linux · OpenRC · bspwm · fish · Neovim**

</div>

---

### About

Linux user and beginner developer exploring systems programming and embedded development.

### Environment

| Component | Setup |
|:--|:--|
| OS | Gentoo Linux |
| Init | OpenRC |
| Kernel | Linux |
| WM | bspwm |
| Display | X11 |
| Shell | fish |
| Editor | Neovim |
| Filesystem | Btrfs |
| Networking | Tailscale |
| Containers | Docker (beginner) |

### Languages

| Language | Status |
|:--|:--|
| Rust | Main learning |
| Go | Second priority |
| Python | Learning · Small scripts |
| Lua | Learning · Small scripts |

### Interests

- Linux internals
- System programming
- CLI/TUI development
- Embedded development
- Microcontrollers

### Tools

| Category | Tools |
|:--|:--|
| Version control | Git |
| Build systems | Cargo, GNU Make, CMake, Meson, Ninja |
| Compilers | GCC, Clang / LLVM |
| Debuggers | GDB |
| Formatters | rustfmt, gofmt, clang-format |
| Linters | Clippy, luacheck |
| Package management | emerge, rustup, pip, LuaRocks |
| Embedded development | PlatformIO, esptool, picotool |
| Terminal utilities | tmux, fzf, ripgrep |
| System utilities | ccache, genkernel, doas |
| Security | GPG, OpenSSH |

### Hardware

**Lenovo ThinkPad T470s**

- Intel Core i5-6300U
- Intel HD Graphics 520

### Development

No projects to showcase yet.

### Cryptographic identity

**PGP**

- Algorithm: Ed25519 (signing) + CV25519 (encryption)
- Creation: 2026-12-22
- Expiration: 2027-12-22

Fingerprint:

```text
04F3 FB41 3C53 A839 B72E 525C FB85 43E1 A728 E18C
```

Public key: [`keys/pgp.asc`](keys/pgp.asc)

**SSH**

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIHuxfsYymFMhW7hOhWYVP256yE3UUiuTM7VJYMZq++QT 6f266fdc1baf2e37@protonmail.com
```

Fingerprint:

```text
SHA256:Xq4Q31iFteHiMqMU50gnRHQZikgFWcn+nsRCyFcfJlY
```

### Verification

Import the public key:

```sh
gpg --import keys/pgp.asc
```

Check its fingerprint:

```sh
gpg --fingerprint 04F3FB413C53A839B72E525CFB8543E1A728E18C
```

Verify the signed README:

```sh
gpg --verify README.md.asc
```

Verify the detached signature of the public key:

```sh
gpg --verify keys/pgp.asc.asc keys/pgp.asc
```

Verify the PGP fingerprint independently through another trusted channel.

---

<div align="center">

`6f266fdc1baf2e37` · 2026

</div>
