# sibe-setup

Standalone installer for [The Sibe Programming Language](https://github.com/sibe-lang/sibe).

`sibe-setup` detects the host OS and CPU architecture (`windows`, `linux`, `macos` across `x86_64`, `x86`, and `aarch64`), downloads the matching release archive into `~/.sibe/bin/` (`%USERPROFILE%\.sibe\bin\` on Windows), and configures `PATH`.

## Building

```bash
sibe build --release . -o sibe-setup
```

On Windows:

```powershell
sibe.exe build --release . -o sibe-setup.exe
```

## License

MIT License. See [LICENSE](LICENSE).
