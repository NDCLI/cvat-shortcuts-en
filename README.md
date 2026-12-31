# CVAT Shortcuts & Mask Tools (EN)

English edition of [NDCLI/tamperscript](https://github.com/NDCLI/tamperscript) 2.3.14.

[Install in Tampermonkey](https://raw.githubusercontent.com/NDCLI/cvat-shortcuts-en/main/cvat-shortcuts.user.js). Disable the Vietnamese edition first to prevent duplicate keyboard and drawing handlers. Reload CVAT. Each edition saves preferences separately per site.

Use **Shortcuts** to customize keys. Press **Alt+M** to cycle through Preserve, Overwrite and Free Draw. Right-click the mode button for mask settings. Press the backtick key to preview head fitting across the frame. This requires at least 80% overlap.

The default mode is Preserve. Faster drawing, erasing through the white rim, automatic head fitting and same-label separation are enabled. The manual trim limit is 100%. Frame actions request confirmation and skip cuts that would erase a whole mask. Automatic processing on finish ignores the manual limit. Auto-fit also applies in Free Draw.

If you draw a head first, it stays intact when it only touches a neighboring person. Draw or edit the matching person to check the head again. For ungrouped heads, automatic fitting requires a clear match covering more than half of the painted head, with no other head already assigned to that person. Use CVAT's Group tool to pair a head with its person explicitly.

On the two internal CVAT servers, automatic trimming skips results that leave only one row or column of pixels.

## Updates

Update both editions together and check the GitHub Actions results for each. Keep the version in the userscript and the settings title in sync. Tampermonkey checks the raw script according to its update schedule.
