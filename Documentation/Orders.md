# Engineering orders

**F9** opens the full panel. **Shift + F9** opens quick orders. You can issue orders anywhere aboard an eligible vessel. The game keeps running while the panel is open.

![Prepare for Departure in progress on Puffin](Orders.png)

Read the machinery summary across the top. **Boiler water** is already inside the boiler. **Feedwater** is the reserve available for pumping. **Bunker** shows stored coal. The green area below tells you what is happening and why an order may be waiting.

## Choose a job

| Order | What happens |
| --- | --- |
| Prepare for Departure | Checks supplies, feeds, charges the grate, lights the fire and builds pressure. Prepares supported feeding and condensing equipment. Leaves movement to you. |
| Raise Steam | Builds steam on the selected boilers. Check the connections and cooling yourself before running the engine. |
| Maintain Steam | Tends working fires to keep a supply of steam. This standing order continues until replaced, interrupted or cancelled. |
| Bank Fires | Cuts the air to save coal during a short stop. Fires can still go out. |
| Night Watch | Choose working steam, reduced steam, banking or shutdown. |
| Shut Down | Stop and isolate propulsion by hand first. Confirm the order to close the draught and secure supported machinery. The boiler cools over time. |

One principal order runs at a time. A valid replacement takes over. **Close** and **Esc** leave your order running. **Cancel order** stops the sequence. Coal already tipped onto the grate stays there. Active duties may still operate after cancellation.

## While you’re ashore

**F9 → Settings → Continue orders ashore** is off by default. Tie up, close the steam stop and put the reverser in neutral. Give the order aboard before stepping onto the quay. The watch uses your coal and water. Board again to issue a new order or resume interrupted work.

Choose **Prepare for Departure** for a single warm-up or **Maintain Steam** to tend a lit boiler. Preset duties alone pause when you step off. A swim, emergency cut or reload still interrupts the watch.

## While you sleep

Moor, stop and isolate the engine. Check water and coal before you choose **Night Watch**. For **Working steam** or **Reduced steam** start with a working fire and connected boiler. The watch consumes real stores through the night. **Bank fires overnight** reduces the air without promising a live fire by morning. **Shut Down** needs confirmation.

When you wake, check the pressure, fire and water. If you need a fresh start, choose **Prepare for Departure**. After loading a save, read the current task and check the fittings before selecting **Resume** or a fresh order. You must admit steam yourself.

## More orders

- **Light or Relight Fires** charges and lights without waiting for steam. **Replenish Fires** adds coal. **Fill Boiler** pumps to the vessel’s working level.
- **Economical Steaming** and **Maximum Steam** set different steam targets on working boilers. The regulator, direction and speed stay under your control.
- **Start Condenser** selects the fitted cooling equipment. **Stop Condenser** increases water demand. A mechanical pump needs shaft rotation. **Start Mechanical Feed** and **Stop Mechanical Feed** adjust its bypass. Check the hand pump when stopped.
- Where individual boilers are available, select one before **Bring Boiler Online** or **Take Boiler Offline**. Keep a working supply to the same steam line under way. Check pressure and the remaining boiler’s capacity.

The equipment determines which jobs appear. A temporarily unavailable order explains what to check. Mistakes are easier to spot in **History**.

## Choose continuing duties

![The Automation tab aboard Puffin with Full Assistance selected](Automation.png)

**Manual** leaves continuous duties off. **Basic Assistance** tends the fire and feedwater, including a mechanical pump where available. **Full Assistance** enables every supported duty, including equipment you fit later. **Custom** lets you change individual rows. Choose **Save & close** to keep changes.

| Duty | Authority |
| --- | --- |
| Automatic firing | Adds bunker coal to an active fire. Use an order to light a cold grate. |
| Automatic feedwater | Uses the hand pump when needed. You refill the tank. |
| Automatic draught | Trims the air. Deliberately closed or banked fires stay that way. |
| Pressure management | Uses the firing and draught duties you enable to balance steam demand. |
| Multiple boilers | Balances working boilers on a shared main. Starting or reconnecting a cold or isolated boiler needs an explicit order. |
| Mechanical feed pump | Adjusts the bypass with the shaft turning. Enable automatic feedwater for hand pump backup. |
| Condenser management | Uses fitted cooling equipment. Restore a deliberately stopped condenser with Start Condenser. |

Choose **This vessel** for a local override or **Global defaults** for ships without one. On suitable vessels you can set a different watch for each boiler. Changing the whole vessel’s preset clears individual boiler overrides. **Use global defaults** restores inheritance.

## Changing your mind

Operate a fitting and the watch gives you priority. Ordinary continuous duties allow time for your adjustment. A held shovel or open door reserves firing. If an order suspends, put the fitting down, check the task and choose **Resume**. A fresh order may carry out its own necessary work even in Manual. To take every job back, cancel the current order and save **Manual**.

On **Settings**, select a shortcut, then press a key or Shift with a key. Press **Delete** to clear an optional binding or **Esc** to cancel rebinding. Individual order shortcuts start unbound. **Tab** and the arrow keys move between controls. **Enter** or **Space** activates the selected control. Warnings and order updates start on. Completion sound and the compact status display start off.

[Cold-start checklist](QuickStart.md) · [Compatibility and removal](Compatibility.md) · [Troubleshooting](Troubleshooting.md)
