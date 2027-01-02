# Changelog

## 0.12.0
- Scenes by chat and voice: "run movie night". Tick each scene on the Azzy devices page first. A scene with a gate,
  garage door, lock or alarm in it cannot be ticked, and every switch or fan in a scene must itself be ticked.

## 0.11.2
- Naming just a room switches its lights: "switch off the study" or "the study room". Plugs, fans and other things in
  the room stay as they are.

## 0.11.1
- Answers read more naturally: "Right now the Geyser and Lounge Light are on." and "Done, the Lounge Light is off."
- A light wired through a wall switch is found when you ask about it by name.
- Say only a device's name and Azzy asks whether you want it on or off.
- Settings such as "Network LED" and "Detach relay" are left out of general answers.
- On a hub without the Azzy integration, apps no longer report that the hub could not be checked.
- Corrected the instructions for `actor_key`.

## 0.11.0
- Switches and fans can be switched by typing or speaking, but only the ones you tick under "Switches and fans" on the
  Azzy devices page. Everything starts unticked. Leave unticked anything that must not be turned off by mistake.
- A ticked switch with "light" in its name is included when you ask for the lights.
- An assistant you allowed to switch lights can also switch what you tick. Check that list before ticking.
- Renaming a device in Home Assistant unticks it.

## 0.10.0
- Lights can be switched on and off by typing or speaking: "turn off the study light", "lights off", "turn it off".
  Fixed rules decide this; Azzy Brain still operates nothing. A command that is not fully understood switches nothing,
  and Azzy reads each light back before saying it is on or off.
- Paired owner and member devices can do this. A voice or messaging assistant cannot until you tick "may switch lights"
  for it on the Azzy devices page.
- Only lights. A light wired through a switch or relay is left alone, and Azzy says so.

## 0.9.0
- Voice assistants: the Azzy devices page can create a setup code for an Azzy agent in Home Assistant. Its key can
  only ask Azzy Brain a question, only from inside the home, and can be removed at any time.

## 0.8.0
- A browser-based app can now delete a Brain conversation, and is told how long to wait when asked to slow down.
- Voice for paired owner and member devices: the hub turns speech into text and Azzy's reply into speech. It uses the
  speech engines of your preferred voice assistant. Speaking cannot operate anything, and nothing said is kept.
- Needs an Azzy app that knows about voice, and speech-to-text and text-to-speech set up on the hub.

## 0.7.0
- Azzy Gateway now chooses the devices and words every answer about the home from its own readings. Azzy Brain only
  works out what is being asked, and still cannot operate anything.
- Doors, gates and garages can be given a sensor on the Azzy devices page. A sensor is trusted only after it has been
  checked both closed and open.
- A device that is not responding, or a sensor that disagrees with its controller, is reported as such.
- Needs an up-to-date Azzy Brain. With an older one, questions about the home are not answered.

## 0.6.0
- Questions to Azzy Brain, for paired owner and member devices. It can only answer: nothing can be operated through it.
- Off until a link file is chosen on the Azzy devices page. Without one, nothing changes.

## 0.5.2
- Removed the check code from the Azzy devices page; phones no longer use it.

## 0.5.1
- The device list shows when each device was paired; a successful pairing is logged.

## 0.5.0
- Pairing by scanning a QR code; a new hub makes its own certificate.
