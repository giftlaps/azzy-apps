# Azzy Gateway

Pairs Azzy phones and panels with this hub, so that none of them holds a Home Assistant token.

## Setup
1. **Settings > People > Users**: add **Azzy Gateway**, not an administrator, local access only. Sign in as that user and
   create a long-lived access token.
2. **Configuration** tab: set `ha_token`, `actor_key` (at least 64 random characters, using only `0`-`9` and `a`-`f`) and `ha_port` (8123
   unless your hub uses another).
3. Turn on **Start on boot** and **Show in sidebar**, then start the app.
4. Open **Azzy devices** in the sidebar to pair a phone by scanning its code.

Remote access needs the settings your Azzy installer provides.

## Voice (optional)

Install a speech-to-text app (such as Whisper) and a text-to-speech app (such as Piper), create a voice assistant that
uses them, and set it as the preferred one. Paired phones and tablets can then speak to Azzy.

## Voice assistants (optional)

Under **Voice assistants** on the **Azzy devices** page, **Create a setup code** and paste it into the Azzy agent in
Home Assistant. The agent can ask questions. It can switch things only if you tick **may switch lights and allowed
devices and run allowed scenes** for it; anyone who can speak to it can then do so. The code is shown once; remove the entry to end it.

## Switching by chat and voice

Paired owner and member devices can type or say *turn off the study light*, *turn on all the lights* or *turn it off*.
A command that is not fully understood switches nothing.

Lights can always be switched. A switch or fan only if you tick it under **Switches and fans** on the **Azzy devices**
page; everything starts unticked. Leave unticked anything that must not be turned off by mistake, such as a fridge,
router, pump, alarm or medical equipment. Doors, gates, garages and locks cannot be operated this way.

### Scenes
Say or type *run movie night*, *turn on the movie night scene* or just *movie night*. Tick the scene under **Scenes** on
the **Azzy devices** page first. A scene with a gate, garage door, lock or alarm in it, or whose contents cannot be
read, cannot be ticked. Every switch or fan in a scene must also be ticked. This is checked again each time it runs.

## Azzy Brain (optional)
Answers questions about the home; the Brain itself operates nothing. On the **Azzy devices** page choose the link file your
Azzy installer provides, then delete the file: it holds this hub's key. The Brain is told the names, rooms and states
of devices, never people, cameras or motion sensors. **Disconnect** on the same page turns it off.

Answers about the home can be wrong or incomplete. Check doors, gates and locks yourself before relying on them.

### Sensors for doors and gates
Under **Azzy Brain** on the **Azzy devices** page, choose the sensor fitted to each door, gate or garage. Then, where you
can see it, close it and press **It is closed now**, open it and press **It is open now**. Until both are done the sensor
is not treated as proof. After moving or replacing a sensor, press **Check again**.
