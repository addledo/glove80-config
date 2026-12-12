# Memory

Before saving anything to memory, prompt the user and get confirmation. Do not save without asking first. New project learnings should be added to this file, not to external memory files.

# ZMK DTS case-folding

ZMK's DTS compiler lowercases node names when generating C identifiers. `vim_O` and `vim_o` both become `vim_o` in the output, causing a redefinition error.

When defining behavior variants that differ only by case (e.g. vim `o` vs `O`, `s` vs `S`), use fully distinct all-lowercase names — e.g. `vim_above` instead of `vim_O`, `vim_to_end` instead of `vim_S`.

# Glove80 binding array structure

The Glove80 binding array must contain exactly 80 keys. Wrong counts cause "not enough keys in map" build errors.

Row structure:
- Row 1 (F-keys): 10 (5 left + 5 right)
- Row 2 (numbers): 12 (6 + 6)
- Row 3 (top alpha): 12 (6 + 6)
- Row 4 (homerow): 12 (6 + 6)
- Row 5 (bottom + thumbs): 18 (6 + 3 thumbs + 3 thumbs + 6)
- Row 6 (bottom extra + thumbs + nav): 16 (5 + 3 thumbs + 3 thumbs + 5)

Row 1 is the most commonly missed — it needs 10 keys, not 5.

# ZMK layer numbering and priority

ZMK checks layers from highest number to lowest. Base layers (MAC_QWERT) must have lower numbers than all overlay layers, otherwise the base layer's explicit bindings shadow the overlay layer and make its keys unreachable.

Current order: MAC_QWERT=0, MAC_SYM=1, NUM=2, MAC_NAV=3, Magic=4, WIN=5, MOUSE=6, MOUSE_L=7.

Any new base layer must be inserted before MAC_SYM (currently 1). Any new overlay layer can be appended at the end. The layer order in the keymap block must match the `#define` values.

# Layout lineage

The layout mirrors the Ferris Sweep config (`~/dev/ferris-sweep-config`) and the MacBook kanata config (`~/.dotfiles/kanata/kanata.kbd`). Shared keys (alphas, home-row mods, SYM layer, the 4 Ferris thumb keys) should match the Ferris; hold-tap timing matches the Ferris `&ht` (balanced, 210ms tapping/quick-tap, no positional hold triggers; `&lt` 220ms). Layer triggers follow kanata: E/I → NUM, F/J → NAV, V → WIN (AeroSpace Ctrl-Alt-keypad), R → MOUSE (ijkl), U → MOUSE_L (esdf).

Mouse keys use upstream ZMK pointing (`CONFIG_ZMK_POINTING=y`, `dt-bindings/zmk/pointing.h`, `&mmv`/`&mkp`), which the moergo-sc/zmk fork supports.

# Unused keys on overlay layers

Unused keys on overlay layers use `&none`, not `&trans`, to avoid layer confusion (e.g. letters typing while a layer is held). Before choosing, consider whether the key is actually used on that layer: keep `&trans` for keys that should still work there, such as the thumb modifiers (lsft/lctl/lgui/rgui/rctl/rsft and ralt) on WIN (shift = move) and the mouse layers (cmd/shift-click).

# Keymap comment tables

The ASCII table comments above each layer's bindings are generated automatically. Never edit them manually.

# Mac-only vim nav

The config is Mac-only; the non-Mac layers (QWERTY, Gallium, SYM, NAV, FUNC, EDIT) were removed. Vim macros live in `vim_macros.dtsi` and are used by `MAC_NAV` (hold F/J).

`Home`/`End` scroll the document instead of moving the cursor in macOS native text views (Safari, Mail, Notes, TextEdit), so vim macros that move to line start/end must use `LG(LEFT)`/`LG(RIGHT)`, not `Home`/`End`.
