# Native Keyboard Brightness Controls for M-Series Macs

Restore tactile keyboard brightness controls on modern MacBooks without installing Karabiner-Elements or overwriting Spotlight, Dictation, or Do Not Disturb keys.

This project documents a small `hidutil` LaunchAgent that maps the standard function-key layer behind `Fn + F1` and `Fn + F2`:

- `F1` / `F2`: screen brightness, unchanged
- `F4` / `F5`: Spotlight / Dictation, unchanged
- `Fn + F1`: decrease keyboard brightness
- `Fn + F2`: increase keyboard brightness

## Why this exists

Recent MacBook Air and MacBook Pro keyboards no longer include dedicated keyboard brightness keys. Most native `hidutil` examples remap visible media keys, which means losing useful default shortcuts. This approach targets the underlying standard F-key codes instead, so the visible top-row behavior stays intact.

## Quick Install

Clone or download the repo, then install the included LaunchAgent:

```bash
mkdir -p ~/Library/LaunchAgents
cp launch-agents/com.local.keyboardbrightness.plist ~/Library/LaunchAgents/
chmod 644 ~/Library/LaunchAgents/com.local.keyboardbrightness.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.local.keyboardbrightness.plist
```

Or create the file manually:

```bash
nano ~/Downloads/com.local.keyboardbrightness.plist
```

Paste this:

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

Then install and load it:

```bash
mv ~/Downloads/com.local.keyboardbrightness.plist ~/Library/LaunchAgents/
chmod 644 ~/Library/LaunchAgents/com.local.keyboardbrightness.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.local.keyboardbrightness.plist
```

If you already loaded a previous version, unload it first:

```bash
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/com.local.keyboardbrightness.plist
```

## Website

This repo is ready for GitHub Pages. Push it to GitHub, then enable Pages from the repository settings using the root folder of the default branch.

## Content

- `index.html`: GitHub Pages website
- `content/article.md`: long-form article for GitHub Gist, Dev.to, Medium, or the repo wiki
- `content/publishing-checklist.md`: GitHub and social publishing steps
- `posts/reddit.md`: short Reddit post draft
