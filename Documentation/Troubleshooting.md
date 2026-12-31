# Questions and troubleshooting

**F9 does nothing.** Close other menus and text fields. Wake up and return to normal play. Check the current profile and [loader log](Installation.md). Older Steamwind versions and duplicate plugins can prevent loading. If another mod uses F9, choose a different key. If necessary, quit and back up `BepInEx/config/net.steampacket.virtualfireman.cfg`. Check `SettingsKey` and `SettingsKeyShift` under `[Operation]`.

**The order I want is missing.** Board your own compatible ship. The menu only shows equipment the ship offers. On Puffin, check the launch is version 0.6.2. The condenser and mechanical feed pump require separate refits at Fort Aestrin. For individual boiler jobs on other ships, choose one boiler first.

**I asked for steam and the gauge is still at zero.** A cold boiler heats the water before it builds pressure. Look for a lit fire, the job description and a rising progress bar. Check the air, empty and rack the shovel, close the fire door and release the pump. A low-water trip requires your intervention. Fix the cause before resuming.

**There’s coal or water right beside the engine. Why is the order waiting?** You must buy and transfer the supplies. Virtual Fireman leaves loose sacks, barrels and drinking water alone. Refill the machinery tank or bunker. Return aboard and select **Resume** if offered.

**I refilled the tank. Why hasn’t the boiler filled?** The feed tank is separate from the boiler. Use **Fill Boiler**, enable feedwater assistance or operate the hand pump. The shaft pump cannot deliver at a standstill.

**The fire went out overnight.** Banking cuts consumption. It cannot keep a fire alive indefinitely. Check stocks and water. Choose a new lighting or departure order.

**My hand adjustment stopped the order.** Release the fitting, read the task and choose **Resume** when ready. A deliberately stopped pump or condenser can need a new start order. A restored order waits for your confirmation.

**I selected Manual but a job is still running.** Open **Orders → Cancel order**. Manual only controls continuous duties. Cancelled work stays done. Close the draught yourself or use **Shut Down** after isolating propulsion.

**The boat is still moving.** Check the steam stop, reverser, sails and current. Even after the stop closes, the hull can coast. The watch never works the helm or mooring lines.

**A save looks wrong.** Stop without saving again. Keep the originals. Restore the matching backup of the whole save folder, game version, plugins and settings together. See [updates and removal](Compatibility.md).

## Reporting a problem

Open **Issues** on the Virtual Fireman repository. Include Sailwind, BepInEx, Steamwind, vessel and add-on versions, other mods, fitted equipment, the order and the displayed task. Say whether the problem followed sleep, loading or a manual adjustment. Share only a short, redacted log excerpt or screenshot. Keep saves and account details private.
