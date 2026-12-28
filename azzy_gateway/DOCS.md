# Azzy Gateway

Pairs Azzy phones and panels with this hub, so that none of them holds a Home Assistant token.

## Setup
1. **Settings > People > Users**: add **Azzy Gateway**, not an administrator, local access only. Sign in as that user and
   create a long-lived access token.
2. **Configuration** tab: set `ha_token`, `actor_key` (at least 32 random letters and numbers) and `ha_port` (8123
   unless your hub uses another).
3. Turn on **Start on boot** and **Show in sidebar**, then start the app.
4. Open **Azzy devices** in the sidebar to pair a phone by scanning its code.

Remote access needs the settings your Azzy installer provides.

## Azzy Brain (optional)
Answers questions about the home; it cannot operate anything. On the **Azzy devices** page choose the link file your
Azzy installer provides, then delete the file: it holds this hub's key. The Brain is told the names, rooms and states
of devices, never people, cameras or motion sensors. **Disconnect** on the same page turns it off.
