# Aether Client

A client mod for Minecraft 1.21.11 on Fabric: 72 built-in mods, profiles, themes, a new main menu and FPS mods that install themselves.

## Install

1. Install [Fabric](https://fabricmc.net/use/installer/) for Minecraft 1.21.11.
2. Put the `aether-loader` file from the [latest release](https://github.com/mennahhhhh/aether-client/releases/latest) in your `mods` folder.
3. Start the game. Press **Right Shift** to open the Aether menu.

You only need the `aether-loader` file. Fabric API is inside, and the other files are used for updates.

## Automatic updates

At each start, before Minecraft loads, Aether checks this page for a new version, downloads it into your `mods` folder and uses it right away. Updates are signed, and unsigned ones are refused. You can switch this off under **Settings** in the Aether menu.

## FPS mods

Aether downloads these performance mods from Modrinth into your `mods` folder: Sodium, Lithium, FerriteCore, Entity Culling, ImmediatelyFast, Dynamic FPS, BadOptimizations, Iris, Krypton and Better Block Entities. They are made by their own authors, not by Aether.

It skips the ones you already have, and does not bring back one you delete. You can switch this off under **Settings** in the Aether menu.

## Keys

| Key | Action |
|---|---|
| Right Shift | Aether menu |
| C (hold) | Zoom, scroll to adjust |
| G | Fullbright |
| N | Auto sprint |
| K | Stopwatch |
| B | Mark a place, while Waypoints is on |
| Y / U | Show the phone / use it with the mouse, while Phone is on |
| Arrow keys | Next, previous, play and mute Shorts |

Every mod can also get its own on/off key on its page in the menu.

## Phone

Turn on **Phone** in the Aether menu, press Y to show it and U to tap, type, drag or resize it.

- **Shorts** plays YouTube Shorts. It needs Chrome, Edge or Brave, because Aether runs one of them hidden while you watch, with its own separate profile in your game folder.
- **Claude** is a chat with Anthropic's AI. It needs your own Claude API key. Anthropic charges the key's owner for each message, and accounts are for adults (18+). The key is saved as plain text in the `.aetherclient` folder of your home folder and is only sent to Anthropic, together with your messages. You can delete it on the Phone page in the menu.

Both are off until you turn the phone on. Not an official YouTube or Anthropic product.

## Slow PCs

Open **Aether > Performance** and choose **Low-End PC**. It draws the world at a lower resolution and keeps the HUD sharp.

## Aether icon

Other Aether players you have met get a small Aether icon by their name. To make that work, Aether marks you in an unused part of the skin settings Minecraft sends to the server. No other server is involved. You can switch off showing yours under **Settings** in the Aether menu.

Some servers have rules about mods such as Fullbright, Hitboxes or No Fog, so check before using them there.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.