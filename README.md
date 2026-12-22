# Holo Dark for omp

[Holo Dark](https://github.com/pasquale95/holo-dark-theme) for the [omp](https://github.com/can1357/oh-my-pi) coding-agent CLI: the JetBrains Dark code palette on the Dark 2026 backgrounds. Thinking is drawn in a dim gray, well below the reply text, so you can tell reasoning from the real answer at a glance.

## Install

Download the theme into omp's custom themes folder:

```bash
mkdir -p ~/.omp/agent/themes
curl -fsSL https://raw.githubusercontent.com/pasquale95/omp-holo-dark-theme/main/holo-dark.json -o ~/.omp/agent/themes/holo-dark.json
```

Then select it in omp under `Settings -> Appearance -> Dark Theme`, or set it in `~/.omp/agent/config.yml`:

```yaml
theme:
  dark: holo-dark
```

Run the same `curl` command again to update.

## Tips

- Reply text uses your terminal's foreground color. Pair it with the Holo Dark terminal colors (background `#191A1B`, foreground `#BBBBBB`) for the intended look.
- omp reloads a custom theme file on save, so you can tweak colors while a session runs.

## License

[MIT](LICENSE)
