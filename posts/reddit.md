# Reddit Draft

## Title

I found a 100% native way to map keyboard brightness controls on M-series Macs, with no Karabiner and no overwritten media keys

## Body

If you have a recent MacBook, you probably know the pain of losing dedicated keyboard brightness keys. Most tutorials suggest using `hidutil` to overwrite top-row keys such as Spotlight, Dictation, or Do Not Disturb. The other common option is Karabiner-Elements, which feels like overkill just to dim the keyboard backlight.

I found a cleaner native workaround: use `hidutil`, but target the standard function-key layer behind the `Fn` modifier.

Result:

- `F1` / `F2` alone: screen brightness, unchanged
- `F4` / `F5` alone: Spotlight / Dictation, unchanged
- `Fn + F1`: decrease keyboard brightness
- `Fn + F2`: increase keyboard brightness

It runs through a tiny LaunchAgent, so the mapping is applied automatically when you log in.

I wrote the full step-by-step guide here:

[Add your GitHub Pages, Gist, Dev.to, or Medium link]

Small caveat: this uses the standard `F1` and `F2` function-key layer, so it may affect apps that rely on those exact function keys. It can also behave differently if your keyboard settings make the top row act as standard function keys by default.
