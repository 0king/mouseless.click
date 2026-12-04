# unicfg.kbd reference edits for Mouseless

`platform/kanata/unicfg.kbd` is a reference copy of the final, hand-maintained
main kanata config. The edits Mouseless needs in the host's
`/etc/kanata/unicfg.kbd` are below. `kanata --check --cfg` must pass before
restarting the service.

`apply-kanata-config.sh` edits `/etc/kanata/unicfg.kbd` in place (timestamped
backup, `kanata --check`, restore on failure) and installs `mouseless.kbd`
plus the kanata service drop-in; it does not install the repo `unicfg.kbd`. If
the host config does not already contain the final `lyr-mouse` changes, copy
`platform/kanata/unicfg.kbd` over it after backing it up, then run
`kanata --check --cfg /etc/kanata/unicfg.kbd`.

## 1. defcfg: stable output name + mouse exclusion

```lisp
(defcfg
  process-unmapped-keys yes
  linux-device-detect-mode keyboard-only
  concurrent-tap-hold yes
  linux-output-device-name "kanata-mouseless"
  linux-dev-names-exclude ("mouseless-mouse")
)
```

Renames the virtual output from `kanata` to `kanata-mouseless` so
`mouselessd` finds it without `/dev/input/eventN` hardcodes (plan §5),
and keeps kanata from re-reading our uinput mouse (loop prevention).

## 2. lyr-base: ControlLeft tap trigger for the overlay (one token)

`defsrc` only accepts physical keys, so the trigger lives in the layer, not
in `defsrc`. In `lyr-base`, replace the `lctl` slot (the first `_` on the row
containing `@sp`) with `@ml-tap`:

```lisp
 (deflayer lyr-base
   ...
-  _  _  _            @sp            _ rctl rmet
+  @ml-tap _  _            @sp            _ rctl rmet
   ...
 )
```

`@ml-tap` is defined in `mouseless.kbd` (the include below):
`tap-hold-release 300 300 (layer-switch lyr-mouseless) lctl`.
A tap (<300 ms) switches to `lyr-mouseless`; holding behaves as left Control.
`ShiftLeft`/`ShiftRight` and every other layer are untouched.

## 3. Include our layers (append at end of file)

```lisp
(include "mouseless.kbd")
```

With: `cp platform/kanata/mouseless.kbd /etc/kanata/mouseless.kbd`
(`include` resolves relative to the main cfg directory.)

Append the include at the **end** (the reference file puts it after all its
own layers, so `lyr-base` stays first). Kanata uses the first `deflayer` in
the expanded file as the startup layer; an include at the top makes
`lyr-mouseless` the startup layer, so the daemon auto-opens the overlay at
startup instead of starting on `lyr-base`.

## Layer contents

`mouseless.kbd` is hand-maintained and installed verbatim. `lyr-base`, the
kanata mouse layers, and the other base layers come from `unicfg.kbd`;
`lyr-free` is obsolete and no longer exists.

In the include:

- `lyr-mouseless` — clean 10×30 overlay. Level-1 keys select a column
  (`asdfghjkl;`); level-2 keys select the row inside it (the whole QWERTY
  letter block, emitted plainly):

  ```text
  qwertyuiop
  asdfghjkl;
  zxcvbnm,./
  ```

  `spc` executes the action and `esc` → base. Modifiers are mapped explicitly
  so base aliases (`@ml-tap`, `@sp`) cannot fire while the overlay is open;
  the daemon needs real Shift/Alt press/release events for monitor switching
  and drag.
- `lyr-mouse-precision` — final precision layer: `i/j/k/l` cursor at 1 px
  per 20 ms, `e/s/d/f` scroll up/left/down/right, `o`/`p` scroll to
  bottom/top, hold `c`/`v` for 200%/300% cursor speed, space left click,
  comma right click, and `m` → `lyr-mouse`. `esc`, `caps`, `bspc`, `ret`,
  and `\` exit to `lyr-base`. All other cells are `_`; because the layer is
  selected with `layer-switch`/`ChangeLayer`, they delegate to `defsrc` and
  type the physical key into the focused app. The daemon does not grab this
  layer. Entered after a `move` when `behavior.free_mode_after_move` is true.
  The hand-maintained include defines no `ml-precision-tap`, so a non-empty
  `keybindings.free_mode_trigger_key` (default empty) is not wired in this
  file.

In `unicfg.kbd`:

- `lyr-mouse` — kanata mouse layer: `i/j/k/l` cursor (10 ms, 5 px), hold
  `c`/`v` for 20%/500% cursor speed, `e/s/d/f` scroll up/left/down/right,
  hold `y`/`u` for slow/fast scroll, `o`/`p` scroll to bottom/top, `n`/`m`
  scroll down/up, space left click, comma right click. `bspc`, `ret`, and
  `\` exit to `lyr-base`; `esc` and `caps` are not remapped. `y`/`u` hold
  `lyr-mouse-slow`/`lyr-mouse-fast` for the scroll-speed variants.

## Hand-maintained include

`mouseless.kbd` is edited by hand and is the source of truth. The
`mouseless-config::render_include` generator and the settings app's
“Save include…” button still emit the pre-final `mlp-*` precision layer; do
not overwrite the installed include with that output until the generator is
updated. `scripts/check-platform.sh` likewise still asserts `mlp-*` and will
fail until those assertions are updated.

## Service (TCP + kill switch, audit W2)

Install `platform/systemd/kanata.service.d-override.conf` as
`/etc/systemd/system/kanata.service.d/mouseless.conf`, then:

```sh
sudo cp platform/kanata/mouseless.kbd /etc/kanata/mouseless.kbd
sudo cp platform/systemd/kanata.service.d-override.conf /etc/systemd/system/kanata.service.d/mouseless.conf
# apply the unicfg.kbd edits above (include appended at the end), then:
kanata --check --cfg /etc/kanata/unicfg.kbd   # must say "config file is valid"
sudo systemctl daemon-reload
sudo systemctl restart kanata.service
ss -tln | grep 7070                            # TCP listening on localhost
```

`--emergency-exit-code 1` is kept for parity, but on Linux kanata raises
`SIGTERM` directly — hence `RestartForceExitStatus=SIGTERM` in the drop-in.
Never add `forceful-exit-code` to defcfg (invalid option).
