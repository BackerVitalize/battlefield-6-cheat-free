# Install

## You need

- Windows 10 / 11 x64, administrator rights
- The current `local.json` from the release notes

## Steps

1. Extract to `C:\BF6` (password in the README)
2. Put the fresh `local.json` into `offsets`
3. Right-click `BF6_menu_1.4.2.exe` → Run as administrator
4. Borderless window
5. Start the game, `F6`

## After a patch

1. New `local.json`
2. Restart the tool
3. Still dead, wait for the offset update

## Symptoms

| Symptom | Fix |
|---|---|
| ESP empty | stale offset file |
| Menu will not open | `F6` taken |
| Vehicles missing | not implemented |
| Closes on start | antivirus quarantine list |

## Uninstall

Delete the folder.
