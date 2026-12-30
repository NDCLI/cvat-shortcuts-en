# CVAT Shortcuts & Mask Tools (EN)

English edition of [NDCLI/tamperscript](https://github.com/NDCLI/tamperscript) 2.3.12.

[Install in Tampermonkey](https://raw.githubusercontent.com/NDCLI/cvat-shortcuts-en/main/cvat-shortcuts.user.js). Disable the Vietnamese edition first to prevent duplicate keyboard and drawing handlers. Reload CVAT. Each edition saves preferences separately per site.

Use **Shortcuts** to customize keys. Press **Alt+M** to cycle through Preserve, Overwrite and Free Draw. Right-click the mode button for mask settings. Press the backtick key to preview head fitting across the frame. This requires at least 80% overlap.

The default mode is Preserve. Faster drawing, erasing through the white rim, automatic head fitting and same-label separation are enabled. The manual trim limit is 100%. Frame actions request confirmation and skip cuts that would erase a whole mask. Automatic processing on finish ignores the manual limit. Auto-fit also applies in Free Draw.

## Updates

Run `node --check cvat-shortcuts.user.js` and `node --test mask-safety.test.cjs`. Increase the userscript version and matching settings title, then push to main. Tampermonkey checks the raw script according to its update schedule.
