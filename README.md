# Split Keyboard

A [CSS Loader](https://github.com/DeckThemes/SDH-CssLoader) theme for the Steam Deck's on-screen keyboard. It splits the keyboard into two glass halves, one per trackpad, with a staggered ergonomic gutter, rounded keycaps and a frosted backdrop.

![Split Keyboard preview](split-keyboard-preview.png)

## Options

| Option | Choices |
|---|---|
| Bigger half | Right (default), Left |
| Gutter width | Narrow, Default, Wide |
| Plate (between the keys) | None, Subtle, Default, Strong, Solid, Solid dark |
| Background | Clear, Frosted (default), Strong blur, Dark glass, Solid, Steam default |
| Float over page | Yes (default), No |
| Size | 100% (default), 95%, 90%, 85%, 80% |
| Side margins | None (default), Small, Medium |

**Bigger half** picks the side that holds most of the keys. Right is the classic split between T and Y. Left moves the split one key over (between 7/8, Y/U, H/J and N/M) for left-handed typing.

Size and side margins shrink the trackpad area along with the keys, so trackpad aim stays lined up.

## Install

Needs [Decky Loader](https://decky.xyz) with the CSS Loader plugin.

Copy the `Split Keyboard` folder to `~/homebrew/themes/` on the Deck, then enable it in CSS Loader:

```bash
scp -r "Split Keyboard" deck@<deck-ip>:~/homebrew/themes/
```

## Tip: reaching the edge keys

Each trackpad covers its own half, so type left-half keys with the left pad and right-half keys with the right. If the keys at the outer edges are still hard to reach, raise **Settings → Keyboard → Trackpad Typing → Trackpad Sensitivity** in Steam.
