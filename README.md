![Brass-rimmed badge with crossed coal shovels and the title Steamwind — Virtual Fireman](Media/Header.png)

# Steamwind — Virtual Fireman

**Free public beta 0.1.0 for Sailwind** · [Get started](Documentation/QuickStart.md) · [Engineering orders](Documentation/Orders.md) · [Questions and help](Documentation/Troubleshooting.md)

You’ve got freight to stow and a chart to check. Who’s minding the fire?

Virtual Fireman lets you give a single engineering order or leave selected jobs running while you work elsewhere aboard. It draws coal from the bunker and water from the feed tank. You still buy and load supplies, keep watch, steer and control the engine.

## Choose your download

- **Already have a compatible vessel?** Open [Virtual Fireman releases](https://github.com/OatmealBowl/Virtual-Fireman/releases) and choose **VirtualFireman-0.1.0.zip**. Install [Steamwind 0.6.1](https://github.com/OatmealBowl/Steamwind/releases) first. Puffin is optional.
- **Starting with [Puffin](https://github.com/OatmealBowl/Puffin)?** The standard bundle includes the launch and Steamwind. The **Complete Bundle** also includes Virtual Fireman. Both leave the engineering to you until you choose otherwise.
- The runtime is in the release ZIP. GitHub’s source archives contain the guides and artwork.

Use Sailwind 1.0.7 on Windows x64 with BepInEx 5.4.23.5. Quit, back up your saves, plugins and settings, then [install one copy](Documentation/Installation.md) of each required plugin.

## A quiet morning at the quay

Keep the boat tied up and the steam stop closed. Load the bunker and reserve, rack the empty shovel and close the fire door. **Open F9, select Prepare for Departure, and let Virtual Fireman raise steam while you prepare for your voyage.** Closing the panel leaves the order running. The game keeps moving too.

**F9 → Settings → Continue orders ashore** is off by default. Tie up, close the steam stop and put the reverser in neutral. Give the order aboard before stepping onto the quay. The watch uses your coal and water. Board again to issue a new order or resume interrupted work.

![Orders aboard Puffin while she raises steam](Documentation/Orders.png)

After the order finishes, check the gauges before casting off. Choose **Automation → This vessel → Full Assistance → Save & close** if you want continued help. **Shift + F9** opens quick orders. A new installation starts in **Manual**.

To remove just Virtual Fireman, quit and move its plugin folder outside the active installation. Keep Steamwind and your ship installed. **You can keep your boat.** [Updating and removing the add-on](Documentation/Compatibility.md)

## Build for the watch

A vessel can offer engineering jobs through Steamwind’s optional API. The panel shows what the vessel supports. Fitting a condenser or a shaft pump can add controls. See the [Steamwind guide for authors](https://github.com/OatmealBowl/Steamwind) and the **EngineeringWatch** guide in the 0.6.1 SDK.

[Changes](CHANGELOG.md) · [Release notes](RELEASE.md) · [Report a problem](https://github.com/OatmealBowl/Virtual-Fireman/issues) · [Permissions](LICENSE.md) · [Credits](THIRD-PARTY-NOTICES.md)

*An unofficial Sailwind mod by OatmealBowl, powered by [Steamwind](https://github.com/OatmealBowl/Steamwind). No endorsement by Raw Lion Workshop.*
