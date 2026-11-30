# Philips Skylight for Home Assistant


> **Beta.** It works for several owners. Back up your Home Assistant first, and only install on a [Bluetooth proxy](https://esphome.io/components/bluetooth_proxy/) that you are willing to reset if necessary.
>
> **One Skylight only.** I have tested this with one Skylight panel. Support for
> several Skylights is not built and not tested. 
> 
>**Own a Skylight?**  Give it a whirl and let me know how it goes. Installation reports, bug reports, feature requests, and pull requests welcome.
> 

The Philips LED Skylight panel comes with a remote and (famously) no smart functionality. It has no app, no Wi-Fi and no Hue support. This project lets Home Assistant act as a
second remote. You get a power toggle, the six modes and dim buttons on your
dashboard and in automations. Your original remote keeps working.
This allows Home Assistant to treat the device as a light entity, enabling you to include your Skylight in your automations, scenes, and more. Home Assistant asks the panel whether it is on or off, so the shown power matches the real panel. The panel does not report its mode, so Home Assistant tracks the mode from its own commands and your remote's presses (see limitations below).
Home Assistant talks to the panel through an [ESPHome Bluetooth proxy](https://esphome.io/components/bluetooth_proxy/). 

The Skylight uses encrypted Bluetooth Mesh with replay protection, so a simple
replay or the [`ble_adv`](https://github.com/NicoIIT/ha-ble-adv) integration can't drive it. This project pairs Home
Assistant as a second remote and sends properly encrypted commands through an
ESPHome Bluetooth proxy. The proxy firmware builds on NicoIIT's
[`esphome-ble_adv_proxy`](https://github.com/NicoIIT/esphome-ble_adv_proxy)
component, from the same `ble_adv` project.


I have tried to make the setup of this as easy as possible, although it required a rather elaborate solution for a relatively simple problem. A setup wizard guides you through the process of installing a custom firmware on your [bluetooth-proxy](https://esphome.io/components/bluetooth_proxy/) and will guide you through all the requisite steps necessary to get the add-on set up.

>I built this project with AI coding agents. Claude Opus 5.5 decoded the remote's Bluetooth protocol, using the [bluetooth-proxy](https://esphome.io/components/bluetooth_proxy/) to capture its messages during pairing and button presses. Codex did further development, and Opus did the refactoring and final implementation. I'm a software developer. I wrote the specifications and reviewed the code, but not with the scrutiny I'd give a high-stakes production project. Use it at your own risk.

## What's new in 0.7.0

**Real power state.** Home Assistant now asks the panel whether it is on or
off, and the panel answers. Before, Home Assistant only guessed the power from
the commands it sent and the remote presses it heard. Now:

- Home Assistant asks after it starts, 5 seconds after any toggle, after the
  proxy reconnects, and once a minute. A wrong power fixes itself within a
  minute.
- If the power is unknown, "turn on" and "turn off" ask the panel first,
  instead of stopping with an error.
- The new **Philips Skylight: Refresh power** action
  (`philips_skylight.refresh_power`) asks the panel at once.
- No new firmware and no new pairing. The proxy you have already works.

Many thanks to [roy1uno](https://github.com/roy1uno), who found that the panel
answers the standard Bluetooth Mesh "Get" question and sent the first version
in [pull request 9](https://github.com/jphelan82/ha-philips-skylight/pull/9).
roy1uno also reported the remote command for the Vita-Up model's UV light. The
[protocol notes](docs/PROTOCOL.md#vita-up-uv) record it. Since 0.8.1, Home
Assistant can send it. See [Vita Up](#vita-up).

Testing on my panel also showed three limits:

- **The panel reports its power, but not its mode.** The mode is still
  tracked from commands and remote presses.
- **Power is still a toggle.** The panel answers the standard Bluetooth Mesh
  "on" and "off" commands, but its light does not follow them. So Home
  Assistant still sends the remote's toggle. Because Home Assistant now knows
  the real power, it toggles only when the panel needs to change.
- **The panel does not report its real brightness.** Its brightness value
  only counts dim commands, and the light ignores the standard "set
  brightness" command. So a brightness slider is not possible yet. See
  [Ideas for later](#ideas-for-later).

## What it does

<p>
  <img src="docs/images/dashboard.png" width="320" alt="The Skylight card on a Home Assistant dashboard. The top tile shows the panel on in Auto rhythm, and glows purple. Below are the six mode buttons, then Correct, Rhythm set, Dim minus and Dim plus.">
  <img src="docs/images/addon-controls.png" width="400" alt="The add-on page after setup: the shown state, On and Relax, with buttons for power, the six modes and dimming, then the Skylight card section and Settings and fixes.">
</p>

- **A light entity.** The Skylight appears in Home Assistant as a light, with
  the six modes as its effects.
- **Power.** Switch the panel on and off from a dashboard, a voice assistant or
  an automation.
- **Real power state.** Home Assistant asks the panel whether it is on or off,
  and the panel answers. A wrong power fixes itself within a minute.
- **All six modes.** Auto rhythm, Refresh, Energize, Focus, Relax and Rest each
  get a button. A mode button also switches the panel on.
- **Dimming.** Dim down and Dim up, one step per tap, or longer with a hold. Setting absolute brightness percentage levels is not supported due to limitations of the device, but I'm considering a hacky way to support this in the future. 
- **The Auto rhythm schedule.** Set the current time as the start of the daily
  schedule, like holding Auto rhythm and Relax on the remote.
- **Vita Up, for Vita-Up models (untested).** A **Toggle Vita Up** button
  toggles the UV-B light from your own automations. The BioUp model does not
  support it. See [Vita Up](#vita-up).
- **Your remote keeps working.** Home Assistant hears its presses and updates
  the shown power and mode.
- **State correction.** If the shown mode is wrong, tell Home Assistant what
  you see. This changes only the record and sends nothing to the panel.
- **Automations, scripts and scenes.** Use the light, the mode buttons and the
  `philips_skylight.dim` action like any other device.
- **Pairing and unpairing.** Pair Home Assistant with the panel, or unpair
  every remote and pair them again, from the add-on page or the integration's
  settings.
- **A ready-made dashboard card.** It uses the remote's icons and colors, and
  the top tile glows in the current mode's color. The integration includes the
  card, so it needs no HACS (the Home Assistant Community Store) and no
  download. Find it in Home Assistant's card picker: search for **Philips
  Skylight**. The add-on can also create a Skylight dashboard for you.
- **Guided setup.** A setup checklist adds the Skylight firmware to your [ESPHome
  Bluetooth proxy](https://esphome.io/components/bluetooth_proxy/), with backups, connects it, pairs the panel and tests it.
- **Guided updates.** After an update, the add-on page lists any step left: a
  Home Assistant restart, new proxy firmware, or a newer card.
- **Local only.** No cloud, no account, no app and no MQTT broker. Everything
  stays on your home network.

## Read this first: what it cannot do

This project is in beta. Please read these limits before you install it.

- **The panel reports its power, but not its mode.** We track the mode by
  listening to the wall remote. Home Assistant also records each mode that it
  sends. Nobody knows how to read the mode from the panel itself. For the
  power, Home Assistant asks the panel whether it is on or off: after it
  starts, 5 seconds after a toggle, after the proxy reconnects, and once a
  minute.
- **The mode can go out of step.** A missed remote press, or a remote press
  while Home Assistant or the proxy is down, leaves the shown mode wrong. When
  that happens, you look at the panel and tell Home Assistant what you see.
  **You can always use the power toggle and modes without relying on accurate
  state information.**
- **The panel cannot answer without power.** If a wall switch or a power cut
  turns the panel off, it cannot answer, and Home Assistant keeps showing the
  last power. When the power comes back, Home Assistant corrects it within a
  minute. See [Light switches](#light-switches).
- **The panel misses some questions.** On my panel, about one question in four
  got no answer. Home Assistant asks a second time when that happens, so a
  miss rarely matters.
- **Power is a toggle.** The panel has one power command. It switches the panel
  off if it is on, and on if it is off. Everything this project gives you uses
  it: the remote's power button, the card's **Skylight** tile and the add-on
  page. Those always work. The panel also answers the standard Bluetooth Mesh
  "on" and "off" commands, but its light does not follow them. They were
  tested on 2026-11-09.

  Home Assistant also adds separate "turn on" and "turn off" commands to every
  light. You get them without asking, in these places:
  - the on/off switch in the light's own dialog and in entity lists,
  - voice assistants, such as "turn off the Skylight",
  - room and "all lights" commands, such as a bedtime automation that turns off
    every light,
  - scenes, and Apple Home through HomeKit.

  For these commands, Home Assistant decides from the power that the panel
  reports. It sends the toggle only when the panel needs to change. If the
  power is unknown, it asks the panel first. These commands go wrong only if
  the shown power is wrong. That can happen for up to a minute after a remote
  press that the proxy missed. A mode button always leaves the panel on, in
  that mode.
- **It supports one Skylight.** It was built and tested with one panel.
  Support for several panels is not built yet. A panel obeys only the senders
  it has paired with. So any panel that paired with Home Assistant responds to
  its commands, and a second panel paired the same way responds too. Home
  Assistant also tracks every compatible remote it hears, so a second panel's
  remote changes the recorded state.
- **The panel accepts at most two remotes, and Home Assistant counts as one.**
  If two remotes already control your Skylight, this does not work unless you
  give one of them up. If you set this up before on another Home Assistant, use
  **Unpair all remotes** first. Then pair Home Assistant, and then your remote.
  In some cases, Home Assistant's pairing seems to count twice and pushes your
  wall remote out. If your remote stops working, see
  [Troubleshooting](#troubleshooting).
- **Setup needs the panel's power switched off and on once**, at its light switch
  or breaker. Use a phone or a portable computer for setup, so you can take it
  with you.
- **You cannot set a brightness level.** The panel's light follows only the
  remote's "dim down" and "dim up" steps. The standard command for a level
  such as 40% changes a value that the panel reports, but not the light. That
  value is only a count of dim commands, so it does not show the real
  brightness either. Each mode also resets the brightness. So Home Assistant
  shows no brightness slider, and Home Assistant ignores a brightness in
  `light.turn_on`. Color temperature has no working command either.
- **A few owners have tried it.** One tested it with the NatureConnect/BioUp
  17.7 × 25.6 inch panel and an ESP32-C3 proxy. The other owners' panel and
  proxy models are unknown.
- **The add-on needs Home Assistant OS or Supervised.** For Container or Core
  installs, use the [integration-only guide](docs/INTEGRATION.md).

## Light switches

You can use the Skylight with an ordinary light switch. Home Assistant reads
the panel's power, so it catches up after you use the switch.

While the switch is off, two limits apply:

- The panel has no power, so it cannot answer. Home Assistant keeps showing the
  last power that the panel reported.
- Home Assistant and the remotes cannot switch the panel on. Only the light
  switch can.

When you turn the switch back on, the panel switches on by itself. Home
Assistant reads that within a minute. The mode cannot be read, so Home
Assistant keeps the mode that it last recorded. If the panel shows a different
mode, use **Correct** on the card.

For full control from the remotes and Home Assistant, leave the switch on. The
switch also helps with pairing, because pairing needs the power switched off
and on once.

If the panel's power runs through a **smart** light switch in Home Assistant, an
automation can show the "off" at once, instead of the last power. Home
Assistant records the power with the **Philips Skylight: Set assumed power**
action. It sets the shown power and sends nothing to the panel. This example
follows a switch named `switch.skylight_wall`:

```yaml
triggers:
  - trigger: state
    entity_id: switch.skylight_wall
    to: ["on", "off"]
actions:
  - action: philips_skylight.set_assumed_power
    target:
      entity_id: light.philips_skylight
    data:
      is_on: "{{ trigger.to_state.state == 'on' }}"
```

When power returns, the panel switches on by itself, so the switch's state is
the panel's power. The mode stays as Home Assistant last recorded it.

## What you need

- Home Assistant OS or Supervised, version 2026.6 or newer.
- A Philips Skylight panel.
- An [ESPHome Bluetooth proxy](https://esphome.io/components/bluetooth_proxy/) near the panel: an ESP32 board with ESPHome
  2026.4.5 or newer. It was tested with an ESP32-C3. An encryption key for its
  [API](https://esphome.io/components/api/) is optional. Without one, any device on your home network can make
  the proxy control the panel. No proxy yet? ESPHome's
  [ready-made projects](https://esphome.io/projects/) page sets one up from your
  browser. Then select **Adopt** on it in ESPHome Device Builder, so that its
  configuration is there.
- [ESPHome Device Builder](https://esphome.io/guides/getting_started_hassio/)
  (or install the firmware yourself). Device Builder is ESPHome's app for Home
  Assistant, and the recommended way. The add-on adds the Skylight firmware to
  the proxy's configuration there, and you install it from Device Builder. To
  install the firmware yourself, build the [`esphome`](esphome/) folder's
  package with your own ESPHome.

## Install

Install the add-on from Home Assistant's own app store, not from HACS (the Home
Assistant Community Store). HACS cannot install add-ons. The add-on installs the
integration for you.

Setup can unpair your wall remote. If it does, pair the remote again after
setup. The setup checklist has a step for it.

1. Select the blue **Show app on My HA** button:

   <!-- ee6ebc3d is the first 8 hex digits of the SHA-1 of the repository address,
   which is how Home Assistant names the repository. Change it if the address changes. -->
   [![Open the Philips Skylight add-on in your Home Assistant](https://my.home-assistant.io/badges/supervisor_app.svg)](https://my.home-assistant.io/redirect/supervisor_app/?app=ee6ebc3d_philips_skylight&repository_url=https%3A%2F%2Fgithub.com%2Fjphelan82%2Fha-philips-skylight)

   The My Home Assistant page opens. Select **Open link**. The first time, it
   asks for your Home Assistant's address. Home Assistant then asks to add this
   repository. Select **Add**, and the **Philips Skylight** add-on page opens.

   Or add the repository by hand: open **Settings → Apps**, select **Install
   app** at the bottom right, then **⋮** at the top right **→ Repositories**.
   Add `https://github.com/jphelan82/ha-philips-skylight`. On older versions,
   **Apps** is called **Add-ons**, and **Install app** is called **Add-on
   store**.
2. On the add-on page, select **Install**. When it is installed, turn on
   **Start on boot**, select **Start**, then select **Open Web UI**.
3. If the page asks you to restart Home Assistant, select **Restart Home
   Assistant**. A restart takes a few minutes. The page shows that Home
   Assistant is restarting, and continues by itself when it is back.
4. Follow the setup checklist on the page. Each step gets a ✓ when it is done.
   1. **Prepare your [Bluetooth proxy](https://esphome.io/components/bluetooth_proxy/).** The step first checks what it needs:
      ESPHome Device Builder, a Bluetooth proxy in it, and Home Assistant's
      connection to that proxy. Each missing item says how to fix it. Then
      choose your proxy and select **Add
      Skylight firmware**. The add-on copies the firmware files into your
      ESPHome folder and adds one line to the proxy's YAML. It keeps a backup.
      Then install it in [ESPHome Device Builder](https://esphome.io/guides/getting_started_hassio/): open the proxy, then **⋮ →
      Install → On the network**. Older versions of Device Builder call the
      last item **Wirelessly**. The page continues by itself when the proxy is
      back. See [When is the install done?](#when-is-the-install-done) A proxy
      that already has the firmware skips this step.
   2. **Connect Home Assistant to the proxy.** With one compatible proxy, the
      add-on does this by itself. With several, choose one.
   3. **Let Home Assistant hear your remote.** Select **Allow**. This turns on
      the proxy's setting **Allow the device to perform Home Assistant actions**.
   4. **Pair Home Assistant with the panel.** See [Pairing](#pairing). The page
      shows "Pairing…" for 10 seconds. Then select **Switch the panel on or
      off**, and say what the panel did.
      Next, check that your wall remote still works. If it does not, pair it
      again: switch the panel's power off and on, wait until it is back on, and
      hold the remote's power button for 10 seconds. Then select **The remote
      works**, **Skip – my remote is already working**, or **I have no
      remote**.
      Finally, choose a mode. The panel switches on in that mode, so Home
      Assistant knows its state.
5. Optional: add the Skylight card to a dashboard. Edit the dashboard, select
   **Add card**, open the **By card** tab, and search for **Philips Skylight**. If the card is not in the
   list, reload the page in your browser. The add-on page can also create a
   Skylight dashboard. You can also use the entities in your own cards.

<p>
  <img src="docs/images/addon-setup.png" width="400" alt="The add-on's setup checklist, step 1: choose a Bluetooth proxy and select Add Skylight firmware. Steps 2 to 4 follow.">
  <img src="docs/images/addon-pairing.png" width="400" alt="The setup checklist at step 4, with steps 1 to 3 ticked: switch the panel's power off and on, wait until it is back on, then select Pair.">
</p>

No app store? Home Assistant Container and Core have none. Use the
[integration-only guide](docs/INTEGRATION.md). It installs the integration
through HACS or by hand.

Already using the Philips Skylight integration? The add-on keeps your light,
settings and pairing. You do not need to pair again.

### When is the install done?

Device Builder builds the firmware first, on the computer that runs Home
Assistant. The first build can take up to 15 minutes, and longer if that
computer is small, such as a Raspberry Pi. Its window never
says that it has finished. Check the add-on page instead: it says "The install
is complete" when the proxy is back with the new firmware. In the Device Builder
log, the install is done when the build messages stop and the proxy's own
messages scroll by. Each of those starts with the time and a letter, such as
`[12:00:01.234][D]`. You can close the window then.

## Bluetooth Proxy

If you don't already have a Bluetooth proxy, creating one is relatively simple. I used an [inexpensive board + antenna from AliExpress](https://www.aliexpress.us/item/3256806898073871.html), which arrived shipped for $9. I 3D printed [this enclosure](https://makerworld.com/en/models/2145189-seeed-studio-antenna-case-esp32-c3-esp32-c6-s3#profileId-2324071), and I plug it directly into the wall with a USB adapter. These can also run other concurrent tasks. For example, I use my proxy to control my subwoofer volume levels. 

## Update

1. **Update the add-on.** Home Assistant offers the update under **Settings →
   Apps**. Select **Update**. The add-on restarts by itself.
2. **Restart Home Assistant, if the page asks.** The add-on installs its copy of
   the integration when it starts. If that copy is new, the page shows
   **Restart Home Assistant**, and Home Assistant shows a notification under the
   bell in the sidebar. A restart of Home Assistant is enough. You do not need
   to restart the host. The add-on never restarts Home Assistant by itself.
   After the restart, reload each dashboard page that was open. Until then, an
   open page keeps the old Skylight card and can show "Custom element not
   found". In the Home Assistant phone app, go to **Settings → Companion app →
   Troubleshooting** and select **Reset frontend cache**. A second notification
   reminds you.
3. **Update the proxy firmware, if the page asks.** The page compares three
   things: the add-on's firmware files, the copies in your ESPHome folder, and
   the firmware number that the proxy reports.
   - If the copies are older, the add-on copies the new files when it starts.
     It keeps a backup of the old files and does not change the proxy's own
     YAML. It does this only for a proxy that already uses the Skylight
     package. If the copy fails, or if you turned off the **Update the firmware
     files** option, the page shows an **Update the firmware files** button.
   - Then, or if the proxy reports an older number, the page asks you to
     install. Home Assistant also shows a notification under the bell in the
     sidebar, which goes away when the proxy reports the new firmware. To
     install: in [ESPHome Device Builder](https://esphome.io/guides/getting_started_hassio/), open the proxy, then **⋮ → Install →
     On the network**. Older versions of Device Builder call the last item
     **Wirelessly**. The proxy is offline for a minute or two, and Home Assistant
     misses remote presses in that time. See
     [When is the install done?](#when-is-the-install-done)
   - If the firmware did not change, the page shows nothing.
4. **Update the card, if the page asks.** The Skylight card from the card
   picker updates by itself. An older full copy of the card does not. If a
   dashboard holds one, the page shows **Update the card**. It replaces only
   that card, with the one from the card picker, and leaves the rest of the
   dashboard as it is.

The page shows a step only when its part changed. An update never needs a new
pairing, and it keeps your settings and the command counter.

After a Home Assistant restart, the light comes back with the power and mode
that it last recorded. A few seconds later, Home Assistant asks the panel for
its power and corrects it. Home Assistant cannot hear the remote while it is
down. So if someone changed the mode with the remote during the restart, use
**Correct**, or press any mode.

## Pairing

The panel ignores Home Assistant until you pair it. Pairing is a one-time step.
Updates do not need it.

1. Switch the panel's power off at its light switch or breaker, then on again.
   The remote's power button does not work for this.
2. Wait until the panel is back on. That can take up to 30 seconds.
3. Select **Pair** straight away. Home Assistant sends the pairing request for
   10 seconds, and the panel blinks.
4. Check that your wall remote still works. If it does not, pair it again:
   switch the power off and on, wait until the panel is back on, then hold the
   remote's power button for 10 seconds until the panel blinks.

Step 4 matters. Pairing Home Assistant can make the panel drop your remote.
Pairing the remote afterward keeps both working. The setup checklist on the
add-on page walks you through all four steps.

The panel listens for pairing only for a short time after it comes back on, so
do not wait long before you select **Pair**. Home Assistant sends a short burst,
like the remote's own 10-second hold. A long stream of requests makes the panel
drop your remote.

You can also pair from **Settings → Devices & services → Philips Skylight →
Configure → Pair this transmitter**, or with the `philips_skylight.pair_transmitter`
action.

Pair Home Assistant only once. Pairing it again can make the panel drop your
remote, so the add-on page refuses it after setup. To pair again, use **Settings
and fixes → Unpair remotes** on the add-on page. It unpairs every remote, pairs
Home Assistant through the setup checklist, and then has you pair your remote.

To make the panel forget **every** remote, use **Configure → Unpair all
remotes**, with the same steps. It removes your remote and Home Assistant.
Afterward, pair Home Assistant first, then pair your remote again with its own
steps. No command removes only one remote. If the request reaches the panel too
late, the panel only switches off. Then try again.

Removing or reinstalling the add-on does not unpair the panel, because the panel
stores the pairing itself. That leftover pairing does no harm: nothing else
sends as Home Assistant's address.

## Everyday use

The Skylight card uses the remote's icons and colors.

| Control | What it does |
|---|---|
| **Skylight** | Toggles the panel, like the remote's power button. It shows the power that the panel reports and the recorded mode, and glows in the mode's color while the panel is on. |
| Mode buttons | Auto rhythm, Refresh, Energize, Focus, Relax and Rest. A mode button also switches the panel on. The recorded mode lights up in the remote's color. |
| **Correct** | Opens a view to fix the recorded mode, or the power if the panel cannot answer. |
| **Rhythm set** | Makes the current time the start of the Auto rhythm schedule. The panel blinks. Auto rhythm does nothing until a start is set. |
| **Dim −** / **Dim +** | A tap is one step. On a dashboard, a hold dims for about 3 seconds after you let go. Keep your finger still, or Home Assistant cancels the hold. On the add-on page, holding keeps dimming until you let go, like the remote. |

## Tell Home Assistant what you see

Do this any time the card shows the wrong mode. A wrong power fixes itself
within a minute. To fix it at once, run **Philips Skylight: Refresh power**.
Record the power by hand only if the panel has no mains power, because then it
cannot answer.

<img src="docs/images/card-correct.png" width="320" alt="The card's correction view: Panel is on and Panel is off, the six modes, Mode unknown and Done, with a note that this changes only what Home Assistant shows.">

1. On the card, select **Correct**. On the add-on page, open **Settings
   and fixes → Correct the shown state**.
2. Select **Panel is on** or **Panel is off**.
3. Select the mode you can see, or **Mode unknown**.
4. On the card, select **Done**.

This changes only Home Assistant's record. It does not send anything to the
light. A mode press on your remote also updates the record by itself. If you
record the wrong power, the next check, within a minute, puts it right.

## Automations

These commands work the same whatever Home Assistant shows:

- `light.toggle` toggles the power.
- `button.press` on a mode button selects that mode, and switches the panel on.
- `button.press` on `button.philips_skylight_toggle_vita_up` toggles the UV-B
  light of a Vita-Up panel. Untested. The BioUp model does not support it.
- `philips_skylight.dim` with `direction: down` or `up` dims by one step. Add
  `hold: 3` to dim like a 3-second hold on the remote.
- `philips_skylight.refresh_power` asks the panel for its power. It fails with
  an error if the panel does not answer twice in a row.

`light.turn_on` and `light.turn_off` decide whether to toggle from the power
that the panel reports. If the power is unknown, they ask the panel first.
`light.turn_on` with an effect always sends that mode.

The light's on and off state follows the panel, so you can use it as a trigger
or a condition. It can be wrong while the panel has no mains power, and for up
to a minute after a remote press that the proxy missed. Do not use the recorded
mode as a trigger or a condition. Nobody can read the mode from the panel.

## Vita Up

The Skylight Vita-Up models have a UV-B (ultraviolet B) light, and their remote
has a **Vita Up** button that toggles it. The **Toggle Vita Up** button in Home
Assistant sends the same command.

**It is untested.** I have a BioUp panel, not a Vita-Up panel, so I cannot
test it. Two Vita-Up owners captured the command from their remotes,
so the bytes are known. Nobody has confirmed yet that a Vita-Up panel accepts
the command from Home Assistant. If you have a Vita-Up panel, please try it and
report the result in
[issue 10](https://github.com/jphelan82/ha-philips-skylight/issues/10).

**The BioUp model does not support it.** A BioUp panel has no UV light. It
shows no change when the button is pressed, and its other controls keep
working.

Call it from an automation or a script, like any other Skylight button:

```yaml
action: button.press
target:
  entity_id: button.philips_skylight_toggle_vita_up
```

- Each press toggles the UV light. On and off send the same command.
- The panel does not report whether the UV light is on, so Home Assistant
  cannot show it.
- The button is hidden. It is not on the Skylight card, the add-on page or the
  dashboards.
- A press of the Vita Up button on the remote shows as `toggle_vita_up` in the
  light's `last_command` attribute. It changes no recorded power or mode.

## Troubleshooting

| Problem | What to try |
|---|---|
| The add-on is not in the store | Check that you can open the repository, and that an add-on release exists. Otherwise, use the local installation. |
| No proxy appears | The setup checklist lists the [Bluetooth proxies](https://esphome.io/components/bluetooth_proxy/) in your ESPHome folder. If none is listed, set up a [Bluetooth proxy](https://esphome.io/components/bluetooth_proxy/) in [ESPHome Device Builder](https://esphome.io/guides/getting_started_hassio/) first. |
| Remote presses do not update the dashboard | Check step 3 of the setup checklist. Move the proxy closer to the panel. Then correct the state. |
| The dashboard shows the wrong power | Wait a minute, or run **Philips Skylight: Refresh power**. If the panel has no mains power, it cannot answer: use **Correct**. |
| The dashboard shows Unknown, or the wrong mode | Use **Correct** and record what you see. |
| **Refresh power** fails with "did not report its power" | The panel has no mains power, or the proxy cannot hear it. Check the panel's switch and the proxy, then try again. Move the proxy closer to the panel if it happens often. |
| The card or the card download says that a control is missing | Turn the Skylight entities back on in **Settings → Devices & services**. |
| The card picker has no Philips Skylight card | Reload the page in your browser. Home Assistant loads the card when the page opens. |
| Your wall remote stops working after setup | Pair your wall remote again first: switch the panel's power off and on at its light switch or breaker, wait until it is back on, then hold the remote's power button for 10 seconds until the panel blinks. Home Assistant keeps working. If that does not help, use **Settings and fixes → Unpair remotes** on the add-on page. It unpairs every remote, then pairs Home Assistant and your wall remote again, in that order. |
| The panel ignores every command | Check that the proxy is online. If the panel still ignores Home Assistant, use **Settings and fixes → Unpair remotes** on the add-on page. Do not pair Home Assistant a second time: the panel can drop your remote. |
| Commands stopped after a Home Assistant rebuild or an older backup restore | On the add-on page, use **Settings and fixes → The panel ignores Home Assistant after a backup restore**. It fixes the command counter without pairing again. |
| An update asks for a restart | Restart Home Assistant from the add-on page. |
| A dashboard shows "Configuration error" or "Custom element doesn't exist" for the Skylight card | Before 0.7.1, Firefox and some phone apps showed this after every load. Update the add-on. Right after an update, the page loaded before the update: reload the page. In the Home Assistant app, go to **Settings → Companion app → Troubleshooting** and select **Reset frontend cache**. If a browser still shows the error after a reload, clear the site data for your Home Assistant address. In Chrome, open the developer tools, then **Application → Storage → Clear site data**. |
| An install or update fails with "not enough free space" | Home Assistant needs about 2 GB free to install any app. Delete old local backups. |

## Ideas for later

- **Parked: a brightness level.** One way is for Home Assistant to count the
  remote's dim steps from a known point, such as right after a mode command.
  That needs the number of steps between full and the lowest level, and
  whether they are equal. A light sensor in the dark showed only two levels, so that is still
  unknown. See the [protocol notes](docs/PROTOCOL.md#other-standard-lighting-messages).
- During setup, offer to link a smart wall switch to the recorded state with an
  automation.
- **A "Refresh power" button on the card.** Today the action is in Developer
  Tools and automations only.
- **Maybe: a UV switch for the Vita-Up model.** Its remote command is known.
  Home Assistant needs a way to read the UV state first, and the panel's own
  safety limits on UV are unknown. See the
  [protocol notes](docs/PROTOCOL.md#vita-up-uv).
- Start the pairing burst by itself when the panel comes back on. The panel
  sends a Bluetooth beacon all the time, so the proxy can tell when its power
  goes off and comes back. Then nobody needs to select **Pair** at the right
  moment.
- **Several Skylights.** Not built yet. Two parts are needed:
  - **Control.** Give each panel its own Home Assistant sender address (`0x7FFE`,
    `0x7FFD`, and so on), and pair each address only with its own panel. This
    needs the panels on separate circuits, because one power cycle opens the
    pairing window of every panel on that circuit. Each panel accepts at most
    two senders, so each panel can have one remote besides Home Assistant.
  - **State tracking per panel.** Home Assistant hears and decrypts every remote
    press, paired or not. The preferred design is a table that maps each
    remote's mesh address to its panel. The user fills it in during setup by
    pressing each remote once. The remotes stay paired to their panels, so they
    keep working without Home Assistant. A panel's relay of a press does not
    help: on 2026-10-13 the panel relayed presses from a remote it had dropped.
  - **This needs each remote to have its own mesh address.** The tested remote
    sends as `0x7FFF`. Whether every remote of this model uses `0x7FFF` is
    unknown. If two remotes share an address, Home Assistant cannot tell their
    presses apart. A capture of a second remote's press answers this. A remote
    paired to two panels controls both, so its presses update both records.
  - **Fallback if remotes share an address:** unpair the remotes from the
    panels, and let Home Assistant forward each press to the right panel from
    that panel's sender address. Then the state is exact. The cost is that the
    remotes stop working whenever Home Assistant, the proxy or Wi-Fi is down,
    and each press has a little more delay.

## More detail

- [Add-on documentation](philips_skylight/DOCS.md): options, permissions,
  recovery and removal.
- [Dashboard guide](docs/DASHBOARD.md): the card, and manual card setup.
- [Integration-only guide](docs/INTEGRATION.md): for installs without add-ons.
- [Protocol notes](docs/PROTOCOL.md): how the panel's Bluetooth Mesh commands
  work, and developer instructions.
- [Validation record](docs/VALIDATION.md): what was tested on real hardware.
- [Releasing](docs/RELEASING.md): how to publish a new version.
