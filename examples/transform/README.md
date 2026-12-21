# Ferris Sweep example

Follow the [quick start](../../TRANSFORM.md#quick-start) to regenerate [`stacked.yaml`](stacked.yaml) and [`stacked.svg`](stacked.svg) from [`ferris_sweep.yaml`](ferris_sweep.yaml) and [`config.yaml`](config.yaml).

The center of each key shows `colemak_dh`. The top corners show `fun` and `sys`, and the bottom corners show `num` and `nav`.
The second diagram shows 30 combos from `colemak_dh` and `num`. The four combos unique to `nav` use the same key pairs as the parentheses and brackets, so the example omits them to avoid overlapping labels.

## Try a different arrangement

To show combos on the keys, change the last argument of `--move-combos` from `stacked_combos` to `stacked` in the quick start.

To draw just the keys, run this command in `examples/transform/`.

```sh
keymap -c config.yaml draw -k ferris/sweep stacked.yaml --select-layers stacked --keys-only -o keys.svg
```

## Parsing ZMK firmware

The quick start uses an already parsed keymap. If you start from the [Ferris Sweep ZMK source](https://github.com/hollowhemlock/zmk-config/blob/05cc83126e459070a86332f26720c807d8217181/config/base.keymap), copy the [`zmk_combos` settings](parse_config.yaml) into your existing keymap-drawer `parse_config` before running `keymap parse`. The names must match your firmware's combo nodes.

To include the four `nav` combos, use that new parse output as the transform input and change the combo move to `--move-combos colemak_dh,nav,num stacked_combos`. The parser settings place the `nav` labels below the other labels on the same key pairs.
