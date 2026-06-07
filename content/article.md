# The Native Fix: Restore Keyboard Brightness Controls on M-Series Macs Without Karabiner

If you own a recent MacBook Air or MacBook Pro, you may have lost the dedicated keyboard brightness keys. Apple moved that control into Control Center, which is awkward if you adjust the backlight often.

Many tutorials recommend Karabiner-Elements, but installing a full key remapping tool just to dim keyboard LEDs can feel excessive. macOS already ships with `hidutil`, a native tool that can remap hardware key codes. The problem is that many examples remap visible top-row keys such as Spotlight, Dictation, or Do Not Disturb.

This workaround keeps those default keys intact.

## The Trick: Use the Fn Layer

When you press `F4` on a modern Mac, macOS receives a media-key code for Spotlight. But when you press a key with `Fn`, macOS can receive the standard function-key code behind that top-row key.

That gives us a clean place to put keyboard brightness controls:

- `F1` / `F2`: screen brightness, unchanged
- `F4` / `F5`: Spotlight / Dictation, unchanged
- `Fn + F1`: decrease keyboard brightness
- `Fn + F2`: increase keyboard brightness

The tradeoff: this uses the standard `F1` and `F2` function-key layer. If an app depends on those keys, this may affect that workflow.

It can also behave differently if your keyboard settings make the top row act as standard function keys by default.

## Step-by-Step Guide

We will create a LaunchAgent so macOS applies the mapping automatically when you log in.

### 1. Create the LaunchAgent file

```bash
nano ~/Downloads/com.local.keyboardbrightness.plist
```

### 2. Paste the configuration

This maps standard `F1` (`0x70000003A`) to keyboard brightness down (`0xFF00000009`) and standard `F2` (`0x70000003B`) to keyboard brightness up (`0xFF00000008`).

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.local.keyboardbrightness</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/hidutil</string>
        <string>property</string>
        <string>--set</string>
        <string>{"UserKeyMapping":[{"HIDKeyboardModifierMappingSrc":0x70000003A,"HIDKeyboardModifierMappingDst":0xFF00000009},{"HIDKeyboardModifierMappingSrc":0x70000003B,"HIDKeyboardModifierMappingDst":0xFF00000008}]}</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
</dict>
</plist>
```

Save and exit with `Ctrl + O`, `Enter`, then `Ctrl + X`.

### 3. Move the file and set permissions

```bash
mv ~/Downloads/com.local.keyboardbrightness.plist ~/Library/LaunchAgents/
chmod 644 ~/Library/LaunchAgents/com.local.keyboardbrightness.plist
```

### 4. Activate the remapping

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.local.keyboardbrightness.plist
```

You should now be able to use `Fn + F1` and `Fn + F2` to control keyboard brightness.

## Uninstall

```bash
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/com.local.keyboardbrightness.plist
rm ~/Library/LaunchAgents/com.local.keyboardbrightness.plist
hidutil property --set '{"UserKeyMapping":[]}'
```

## Why This Is Nice

It is native, lightweight, reversible, and does not require a background keyboard remapping app. Most importantly, it leaves the visible media keys alone.
