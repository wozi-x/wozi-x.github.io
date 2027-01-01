# Mac setup

Open Terminal as your usual Mac user. Run without `sudo` and enter your Mac
login password if the installer asks for administrator access.

```sh
curl -fsSL https://wozi-x.github.io/mac | /bin/bash -p
```

| Menu | Purpose | Access |
| --- | --- | --- |
| **1 · Work** | [Public apps and settings](https://github.com/wozi-x/MacSetupWork) | No personal GitHub sign-in |
| **2 · Personal** | Private apps and development tools | GitHub sign-in and access to the private setup |

Both paths prepare Command Line Tools and Homebrew. App Store apps require
manual sign-in. Personal prepares GitHub CLI and 1Password before sign-in.
Project signing stays separate.

## Skip the menu

Use `--work` or `--personal` to start one route directly. Use `--status` to
check the last setup choice and installed tools without changing the Mac.
Earlier Base receipts display as Work. Earlier Dev and Admin receipts display
as Personal. A missing receipt displays as unknown.

```sh
curl -fsSL https://wozi-x.github.io/mac | /bin/bash -p -s -- --status
```

## Work with local settings

To use an existing configuration directory, pass its absolute path to the
installer. A local Brewfile replaces the full public package list, including
GitHub CLI and 1Password. Keep employer-specific settings local.

```sh
curl -fsSL https://wozi-x.github.io/mac |
  PKGMACSETUP_BASE_CONFIG_DIR="$HOME/mac-setup" /bin/bash -p -s -- --work
```

The [standalone guide](https://github.com/wozi-x/MacSetupWork#quick-start)
also covers read-only checks and preference groups.

## How it starts

The `/mac` endpoint downloads the complete
[installer Gist](https://gist.github.com/wozi-x/3a9aea7de1296af6147bacaaae96f6fb),
checks its shell syntax and then executes it. Older scripts can still use `--base`
for Work and `--dev` for Personal. Replace any Admin selection with `--personal`.
