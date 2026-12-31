# Changelog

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
