# Compatibility, updates and removal

Use Sailwind 1.0.7 on Windows x64 with BepInEx 5.4.23.5. Other combinations need separate testing.

| Plugin | Version | What else you need |
| --- | --- | --- |
| Steamwind | 0.6.1 | BepInEx and a compatible ship to use the machinery |
| Virtual Fireman | 0.1.0 | Steamwind 0.6.1 and a vessel that offers engineering controls |
| Puffin, optional | 0.6.2 | Steamwind 0.6.1. You can run the launch entirely by hand. |

Earlier Puffin builds lack the full orders interface. Older Steamwind releases cannot load this add-on. Support on other vessels depends on their author’s integration. Steamwind’s API number alone cannot establish compatibility.

## Add the watch to an existing career

1. Quit Sailwind. Make a [complete backup](Installation.md) including previous ZIPs, saves, plugins and settings.
2. Check which installation or mod profile you actually start. If Steamwind or your ship needs updating, move the old product folders outside the game first. Install one matched copy of each product. Preserve settings and unrelated plugins.
3. Install Virtual Fireman once. Leave ownership and cargo in place. You keep your current career. At the main menu, check the log for missing dependencies, older versions or errors before loading.
4. Check your possessions, gauges, name, paint, upgrades, control bindings and automation preferences before saving. Quit and reload to check the same slot. If anything is wrong, stop and restore the full matched backup.

## Remove only Virtual Fireman

Cancel any active order. Select Manual, leave the boat secured, save normally and quit. Back up again. Move **BepInEx/plugins/VirtualFireman** outside the game. Leave your ship and Steamwind installed. You can keep playing that career by hand. **No vessel withdrawal is required for this add-on.**

Keep **BepInEx/config/net.steampacket.virtualfireman.cfg** to retain your settings on reinstall. For a clean start, back it up outside the game and move the original out while the game is closed. An installation with no saved preferences starts in Manual.

## Removing Puffin or Steamwind

Keep Steamwind while any vessel, add-on or career needs it. To remove Puffin, follow the **Withdrawal.md** supplied with Puffin in every affected career, with the launch and framework installed. You surrender the boat and equipment without reimbursement. Taking the files out first can break loading.
