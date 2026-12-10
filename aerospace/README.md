# AeroSpace (macOS)

Keyboard-driven workspaces and optional tiling. Replaces `F3` / Mission Control
for switching windows and Spaces.

## Install

```bash
brew install --cask nikitabobko/tap/aerospace
stow aerospace
```

`homebrew/Brewfile` is the Linux (flatpak) list that `brew-sync` regenerates, so
the cask is installed by hand rather than added there.

Grant Accessibility permission when prompted, then launch AeroSpace once.
`start-at-login = true` takes care of later boots.

## Design decisions

- **`ctrl+alt` is the modifier, not `alt`.** kitty binds `alt+hjkl`,
  `alt+shift+hjkl` and `alt+1..9` (`macos_option_as_alt yes`); AeroSpace grabs
  hotkeys globally, so using `alt` would stop them reaching kitty. caps_lock is
  ctrl via [Karabiner](../karabiner/README.md), and the `aerospace-modifier` rule there
  also turns right Command into Ctrl+Option, so the whole layer is one key.
- **Tiling by default, Rectangle retired.** Both tools fight over window
  position and size (Rectangle's moves get snapped back into the tile), so
  AeroSpace owns layout. Apps that should stay floating (System Settings,
  Finder, Calculator, Activity Monitor) have `[[on-window-detected]]` rules;
  any single window can be toggled with `ctrl+alt+f`.
- **AeroSpace workspaces replace native Spaces.** It keeps hidden windows
  off-screen instead of using macOS Spaces, so Mission Control will not show
  them. Pick one system; do not mix.
- **Workspaces are pinned to displays.** 1-3 on the built-in screen, 4-9 on the
  external one (`[workspace-to-monitor-force-assignment]`), so a workspace key
  never drags a workspace off the other screen. With no external attached,
  everything falls back to the main display. `secondary` means "the display that
  is not main", so keep the built-in screen as the main display in System
  Settings → Displays.
- **The config is stowed directly.** Unlike Karabiner, AeroSpace never rewrites
  its own config file.

## Keys

| Keys                     | Action                               |
| ------------------------ | ------------------------------------ |
| `ctrl+alt+h/j/k/l`       | Focus left/down/up/right             |
| `ctrl+alt+shift+h/j/k/l` | Swap with neighbour                  |
| `ctrl+alt+1..9`          | Go to workspace                      |
| `ctrl+alt+shift+1..9`    | Send window to workspace             |
| `ctrl+alt+tab`           | Previous workspace                   |
| `ctrl+alt+f`             | Toggle floating / tiling             |
| `ctrl+alt+z`             | Toggle fullscreen                    |
| `ctrl+alt+/` / `,`       | Tiles / accordion layout             |
| `ctrl+alt+-` / `=`       | Resize                               |
| `ctrl+alt+[` / `]`       | Focus previous/next monitor          |
| `ctrl+alt+shift+[` / `]` | Send window to previous/next monitor |
| `ctrl+alt+shift+r`       | Reload config                        |

### Layout mode (`ctrl+alt+;`)

Rarer layout surgery, as single keys. Release the chord after entering. `Esc` or
`Enter` leaves; one-shot actions leave on their own.

| Key             | Action                                          |
| --------------- | ----------------------------------------------- |
| `h/j/k/l`       | Move window within the tree (repeats)           |
| `shift+h/j/k/l` | Join with neighbour into a new group (one-shot) |
| `/` / `,`       | Tiles / accordion layout (one-shot)             |
| `b`             | Balance sizes (one-shot)                        |
| `r`             | Flatten the workspace tree (one-shot)           |
| `-` / `=`       | Resize (repeats)                                |
