# Broadcast Desk for Stream Deck

_User guide · version 1.1.2_

Run OBS Studio like a broadcast console. Broadcast Desk gives your Stream Deck 57 actions for OBS Studio, enough to fill a Stream Deck XL twice. Every key shows what is happening in OBS right now: backlit console buttons with red / green tally, multiviewer scene tiles with live previews, VFD-style timers and read-outs, LED audio meters.

## 1. What you need

- The Stream Deck app 6.9 or newer, on macOS 12+ or Windows 10+.
- OBS Studio 28 or newer. The WebSocket server that the plugin talks to is built into OBS.
- Any Stream Deck with keys. On Stream Deck + 8 of the actions also work on the dials and touch strip.

## 2. Install

1. Double-click the file **Broadcast Desk.streamDeckPlugin**.
2. The Stream Deck app opens and asks to install the plugin. Confirm.
3. The actions appear in the **Broadcast Desk** category in the action list on the right. Drag them onto keys.

## 3. Connect to OBS (once)

1. In OBS, open **Tools → WebSocket Server Settings**.
2. Tick **Enable WebSocket server**. Click **Show Connect Info** to see the port (usually 4455) and the password.
3. In the Stream Deck app, click any Broadcast Desk key. At the bottom of its settings, open **OBS connection**.
4. Enter the computer (**127.0.0.1** when OBS runs on the same computer), the port and the password. Click **Save and connect**.

All keys share this one connection. The dot at the top of the settings shows the status: green = connected, amber = connecting, red = OBS is closed or the password is wrong. If OBS is closed, every key says so and the plugin reconnects by itself when OBS starts again.

**OBS on another computer:** enter that computer’s IP address instead of 127.0.0.1 and allow port 4455 in its firewall.

## 4. The actions

### Scenes

**Scene** — Switch to a scene. Shows red PGM / green PVW tally and a live preview of the scene.
  Settings: Scene: picked from OBS; Press sends to: Preview in Studio Mode, else Program · Program (live) · Preview; Press again to take: on · off; Live preview: On (1 fps) · Smooth (2 fps) · Off; Label (empty = scene name).

**Scene Cycle** — Step to the next or previous scene. The key shows which scene comes next. On Stream Deck + the dial browses the scene list.
  Settings: Direction: Next scene · Previous scene; Press sends to: Preview in Studio Mode, else Program · Program (live) · Preview; Scenes.
  Stream Deck + dial: turn = browse scenes, push = go to the scene.

**Previous Scene** — Go back to the scene that was live before. The key shows its name.
  Settings: Press sends to: Program (live) · Preview in Studio Mode, else Program.

**Scene Rotation** — Rotate through chosen scenes automatically, for example sponsors or a break loop. Press to start or stop.
  Settings: Scenes; Seconds each; Label (empty = rotation).

**Fade to Black** — Fade the program to a black or holding scene. Press again to fade back to the scene you came from.
  Settings: Black scene: picked from OBS; Transition: picked from OBS (empty = fade (or the current one)); Duration (ms).

**Safe Scene** — Emergency button: cut straight to a safe scene (BRB, technical difficulties) and mute the microphones. Press again to go back.
  Settings: Safe scene: picked from OBS; Mute all audio: on · off.

**Source Tally** — A tally light for one source, for example a camera: red when it is on Program, green when it is on Preview, also inside nested scenes and groups.
  Settings: Source: picked from OBS; Label (empty = source name).

**Studio Mode** — Turn Studio Mode (Preview / Program) on or off.

### Transitions

**Transition** — Take Preview to Program with Auto, Cut or a chosen transition. On Stream Deck + the dial moves the T-Bar.
  Settings: Transition: Auto (current transition) · Cut · A specific transition; Use: picked from OBS; Duration (ms) (empty = keep current).
  Stream Deck + dial: turn = move T-Bar, push = take.

**Transition Select** — Choose the transition OBS uses, without taking. The key lights up while it is the current one.
  Settings: Press: Use one transition · Step through all transitions; Transition: picked from OBS.

**Transition Duration** — Make transitions faster or slower. Shows the current duration.
  Settings: Key press: Set a duration · Longer · Shorter; Duration (ms); Step (ms).
  Stream Deck + dial: turn = duration ±50 ms, push = set to the chosen duration.

### Output

**Stream** — Go live or end the stream. Shows the live time and bitrate.
  Settings: Press: Toggle (start / stop) · Start only · Stop only; Stop safety: Hold to stop (0.7 s) · Stop on press; Second line: Bitrate · Nothing.

**Record** — Start or stop recording. Shows the recording time and file size.
  Settings: Press: Toggle (start / stop) · Start only · Stop only; Stop safety: Hold to stop (0.7 s) · Stop on press; Second line: File size · Nothing.

**Pause Recording** — Pause or resume the running recording.

**Start Show** — One key for the whole show: switch to the opening scene and start streaming and recording together. Hold to end both.
  Settings: Start: Stream and recording · Stream only · Recording only; Opening scene: picked from OBS (empty = keep the current scene); Stop safety: Hold to stop (0.7 s) · Stop on press.

**Replay Buffer** — Save the last seconds as a clip. Hold to turn the buffer on or off.
  Settings: Press: Save replay (hold: buffer on / off) · Buffer on / off.

**Instant Replay** — Save the replay and play it on air right away: loads the clip into a media source, cuts to the replay scene and comes back when the clip ends.
  Settings: Player source: picked from OBS; Replay scene: picked from OBS; Go back when done: on · off.

**Virtual Camera** — Start or stop the OBS virtual camera.
  Settings: Press: Toggle (start / stop) · Start only · Stop only.

**Chapter Marker** — Add a chapter marker to the recording, or split the file.
  Settings: Press: Add chapter marker · Split recording file; Chapter name (empty = automatic).

**Output** — Start or stop any other OBS output, for example NDI, multistream or source-record outputs from OBS plugins.
  Settings: Output: picked from OBS; Stop safety: Hold to stop (0.7 s) · Stop on press; Label (empty = output name).

### Audio

**Mute** — Mute or unmute an audio source, with a live level meter on the key.
  Settings: Audio source: picked from OBS; Level meter: on · off; Label (empty = source name).

**Volume** — Change the volume of an audio source. On Stream Deck + the dial sets the volume and a push mutes.
  Settings: Audio source: picked from OBS; Key press: Volume up · Volume down · Set to a level; Step (dB); Level (dB); Label (empty = source name).
  Stream Deck + dial: turn = volume, push = mute.

**Push to Talk** — The microphone is live only while you hold the key, then mutes again.
  Settings: Audio source: picked from OBS; Level meter: on · off; Label (empty = source name).

**Push to Mute** — Cough button: the microphone is muted while you hold the key.
  Settings: Audio source: picked from OBS; Level meter: on · off; Label (empty = source name).

**Mute Group** — Mute or unmute several audio sources with one press, or all of them. Shows how many are muted.
  Settings: Sources: The ones ticked below · All audio sources; Group; Press: Toggle (mute all / unmute all) · Mute · Unmute; Label (empty = group name).

**Audio Fade** — Fade an audio source smoothly out or in, for example music at the end of a break.
  Settings: Audio source: picked from OBS; Press: Fade out / fade back in · Fade out · Fade in to a level; Fade in to (dB); Fade time (s); Label (empty = source name).

**Audio Duck** — Talk over the music: lowers a source while you hold the key (or until you press again) and brings it back smoothly.
  Settings: Audio source: picked from OBS; Lower by (dB); Press: Duck while held · Press on, press off; Label (empty = source name).

**Audio Monitor** — Hear a source in your headphones: switch audio monitoring on or off.
  Settings: Audio source: picked from OBS; Press: Off ↔ Monitor and output · Off ↔ Monitor only · Step through all three; Label (empty = source name).

**Audio Track** — Route a source to a recording track (1–6) or take it off. The key shows all six tracks.
  Settings: Audio source: picked from OBS; Track: Track 1 · Track 2 · Track 3 · Track 4 · Track 5 · Track 6; Press: Toggle · On · Off; Label (empty = source name).

**Audio Balance** — Pan a source left or right. On Stream Deck + the dial pans and a push centres it.
  Settings: Audio source: picked from OBS; Key press: Set a position · Step left · Step right; Position; Step; Label (empty = source name).
  Stream Deck + dial: turn = pan left / right, push = centre.

**Audio Sync Offset** — Fix lip sync: delay a source by a few milliseconds. Shows the current offset.
  Settings: Audio source: picked from OBS; Key press: More delay · Less delay · Set an offset; Step (ms); Offset (ms); Label (empty = source name).
  Stream Deck + dial: turn = offset ±10 ms, push = set to the chosen offset.

### Sources

**Source Visibility** — Show or hide a source in a scene.
  Settings: Scene: picked from OBS (empty = current program scene); Source: picked from OBS; Press: Toggle · Show · Hide; Label (empty = source name).

**Source Switcher** — Show one source and hide the others in the same scene, for example camera angles or layouts inside one scene.
  Settings: Scene: picked from OBS (empty = current program scene); Show: picked from OBS; Hide; Label (empty = source name).

**Source Lock** — Lock or unlock a source so it cannot be moved by accident.
  Settings: Scene: picked from OBS (empty = current program scene); Source: picked from OBS; Press: Toggle · Lock · Unlock; Label (empty = source name).

**Position Preset** — Save where a source sits (position, size, crop) and put it back there with one press, for example picture-in-picture corners.
  Settings: Scene: picked from OBS (empty = current program scene); Source: picked from OBS; Position; Move: Smooth (0.4 s) · Instant; Label (empty = preset name).

**Lower Third** — Show a lower third for a few seconds, optionally with new text, then hide it again. Press while it shows to hide it now.
  Settings: Scene: picked from OBS (empty = current program scene); Graphic: picked from OBS; Text source: picked from OBS (empty = keep the text); Text (empty = name · title); Show for (s); Label (empty = lower third).

**Filter** — Turn a filter on a source or scene on or off.
  Settings: Source: picked from OBS; Filter: picked from OBS; Press: Toggle · Turn on · Turn off; Label (empty = filter name).

**Filter Value** — Change a number inside a filter: brightness, blur size, gain, delay and so on. On Stream Deck + the dial turns it like a knob.
  Settings: Source: picked from OBS; Filter: picked from OBS; Setting: picked from OBS; Key press: Up · Down · Set a value; Step; Set to; Label (empty = value name).
  Stream Deck + dial: turn = change the value, push = back to default.

**Text** — Change the text of a text source: one fixed text, or step through several (scores, names, topics).
  Settings: Text source: picked from OBS (empty = choose…); Press: Set this text · Step through texts · Clear; Text (empty = new text); Texts (empty = first | second | third); Label (empty = text).

**Browser Refresh** — Reload a browser source (alerts, chat, overlays) without opening OBS.
  Settings: Browser source: picked from OBS; Label (empty = source name).

**Source Window** — Open the properties, filters or interact window of a source in OBS.
  Settings: Source: picked from OBS; Open: Properties · Filters · Interact (browser sources); Label (empty = source name).

### Media

**Media Control** — Play, pause, restart or stop a media source. Shows the time left.
  Settings: Media source: picked from OBS; Press: Play / Pause · Restart · Stop · Next (playlist) · Previous (playlist); Label (empty = source name).

**Media Seek** — Jump forward or back in a media source, or to an exact time. On Stream Deck + the dial scrubs.
  Settings: Media source: picked from OBS; Press: Jump forward · Jump back · Go to a time; Seconds; Label (empty = source name).
  Stream Deck + dial: turn = scrub 1 s per step, push = play / pause.

**Screenshot** — Save a full-resolution screenshot of the program or a source.
  Settings: Source: picked from OBS (empty = program output); Folder (empty = recording folder); Format: PNG · JPG.

### Show Tools

**On Air Light** — A studio warning light: ON AIR while you stream, REC while you record. Put it where the whole team can see it.
  Settings: Lights for: Stream and recording · Stream only · Recording only.

**Stream Health** — Bitrate graph of the last 40 seconds, dropped frames and network warnings in one key.

**Stats** — Live OBS health: CPU, FPS, dropped frames, bitrate, disk. Press to cycle.
  Settings: Show: CPU usage · Frame rate · Dropped frames (stream) · Skipped frames (render) · Stream bitrate · Free disk space · Memory used; Press to cycle: on · off.

**Clock** — Time of day, UTC or a stopwatch on a key. Works even when OBS is closed.
  Settings: Show: Time (24 h) · Time (12 h) · UTC time · Stopwatch (press start / stop, hold reset); Label (empty = clock).

**Countdown** — Count down to the show. Optionally shows the time in an OBS text source and switches scene or goes live at zero. Press start / pause, hold reset.
  Settings: Time (empty = mm:ss); At zero: Nothing · Switch to a scene · Go live · Go live and record; Scene: picked from OBS; Show in: picked from OBS (empty = only on the key); Label (empty = countdown).

**Counter** — Count anything (score, goals, rounds) and show it in an OBS text source. Keys with the same counter name share the number. Hold to reset.
  Settings: Counter name; Press: Add · Subtract · Only show the number; Step; Reset to; Show in: picked from OBS (empty = only on the key); Text format (empty = {n}).

**Scene Collection** — Switch to another scene collection. The key lights up when it is the current one.
  Settings: Scene collection: picked from OBS; Safety: Hold to switch (0.7 s) · Switch on press.

**Profile** — Switch to another OBS profile (stream and output settings). Not possible while live or recording.
  Settings: Profile: picked from OBS; Safety: Hold to switch (0.7 s) · Switch on press.

**Projector** — Open a full-screen projector: Multiview, Program, Preview or any scene or source, on the monitor you choose.
  Settings: Show: Multiview · Program · Preview · A scene or source; Scene or source: picked from OBS; Monitor: picked from OBS (empty = in a window).

**OBS Hotkey** — Trigger any OBS hotkey by name, including plugin and script hotkeys.
  Settings: Hotkey: picked from OBS; Label (empty = hotkey).

**Raw Request** — For experts: send any obs-websocket 5 request with your own data.
  Settings: Request (empty = setinputmute); Data (JSON) (empty = {"inputname":"mic/aux","inputmuted":true}); Label (empty = request).

**OBS Status** — Shows whether the plugin is connected to OBS, the OBS version and the live scene. Press to reconnect now.

**Label** — A label key to organise your deck: a title and a colour, no action.
  Settings: Title; Second line (empty = optional); Colour: Red · Amber · Green · Blue · Violet · White · Dark.

## 5. Reading the keys

- **Scene keys:** red border + PGM / LIVE = on Program. Green border + PVW / PREVIEW = on Preview (Studio Mode). The picture is a live preview of the scene, 1 or 2 times per second (you can turn it off per key).
- **Stream / Record:** live time, plus bitrate or file size. The key turns red while you are live or recording.
- **Hold to stop:** while live or recording, a short press does nothing and the key shows HOLD. Keep the key pressed for 0.7 s to stop. You can switch this off per key (Stop safety).
- **Replay Buffer:** press to save a clip, hold to turn the buffer on or off.
- **Mute:** the live level meter moves with the sound, so you can see the mic is working before you unmute.
- **Tally:** red = the source is on Program, green = on Preview, also when it sits inside another scene or a group.
- **Hold keys:** besides stream and record, Show, Output, Scene Collection and Profile keys need a 0.7 s hold to stop or switch, and Countdown, Counter and Stopwatch keys reset on a hold. The key shows what the hold will do.
- **Not set up yet:** a key that still needs a scene, source or filter is grey and says PICK … until you choose one in its settings.
- **Short messages** appear on the key for a moment when something needs attention: OFFLINE (OBS closed), PASSWORD (wrong password), NOT FOUND (the scene or source no longer exists), STUDIO OFF (needs Studio Mode), OFF IN OBS (the feature is off in OBS settings), NOT REC (needs a running recording), PICK … (the key is not set up yet).

## 6. Stream Deck +

Put any of these 8 actions on a dial. The touch strip shows the name, the current value and a bar; touching the strip does the same as pushing the dial.

- **Scene Cycle:** turn = browse scenes, push = go to the scene.
- **Transition:** turn = move T-Bar, push = take. The take finishes when the T-Bar reaches the end.
- **Transition Duration:** turn = duration ±50 ms, push = set to the chosen duration.
- **Volume:** turn = volume, push = mute. The strip also shows a live meter.
- **Audio Balance:** turn = pan left / right, push = centre.
- **Audio Sync Offset:** turn = offset ±10 ms, push = set to the chosen offset.
- **Filter Value:** turn = change the value, push = back to default.
- **Media Seek:** turn = scrub 1 s per step, push = play / pause.

## 7. Good to know

- Renaming a scene or an audio source in OBS updates the keys automatically.
- All actions work in Stream Deck multi-actions. Inside a multi-action, stop actions run at once (no hold).
- Chapter markers need OBS 30.2 or newer and the Hybrid MP4 recording format.
- The Replay Buffer must be enabled in OBS: Settings → Output → Replay Buffer.
- Screenshots are saved in the OBS recording folder unless you choose a folder on the key.
- Live scene previews ask OBS for a small picture once or twice per second for each scene key. On a slow computer, set Live preview to Off on keys you do not need it on.
- Timers keep running when you switch Stream Deck pages: clock, stopwatch, countdown, counter, scene rotation and lower thirds.
- Clock, Countdown, Counter and Label keys also work while OBS is closed. The OBS Status key shows whether OBS is connected.
- Instant Replay needs the Replay Buffer and a Media Source in a replay scene. It saves the last seconds, plays them in that scene and goes back to the previous scene when the clip ends.
- Position Preset: place the source in OBS first, then click Save current position in the key settings. The key moves the source back there, smoothly or at once.
- OBS does not allow a profile change while streaming or recording, so the Profile key waits until both are stopped.
- Raw Request sends any obs-websocket 5 request with your own JSON data, for things no other key does.

## 8. Troubleshooting

| The key shows | What to do |
|---|---|
| OBS OFFLINE | Start OBS. Check that the WebSocket server is enabled (step 3) and that the computer and port are right. |
| PASSWORD / red status dot | Copy the password again from Tools → WebSocket Server Settings → Show Connect Info and click Save and connect. |
| NOT FOUND | The scene, source, filter or transition was deleted in OBS. Pick it again in the key settings. |
| Empty lists in the settings | Connect to OBS first. The lists are read from OBS. |
| UPDATE OBS | This feature needs a newer OBS Studio. |

## 9. Privacy

Broadcast Desk connects only to the OBS address you enter (by default this computer). It does not use the internet, collects no data and has no analytics. The OBS password is stored by the Stream Deck app on your computer.

## 10. Licence

This free download grants a personal licence to use Broadcast Desk on your own computers, for personal and commercial work. Please do not share or resell the files. The full text is in LICENSE.txt; third-party parts (resvg, ws, open-source fonts) are listed in THIRD_PARTY_NOTICES.txt. Broadcast Desk is an independent product and is not affiliated with the OBS Project or Elgato. Support: email kotagimna@gmail.com. No payment is required for this free edition.


## Free promotional edition

This edition is free to install and use, including all of its existing actions. No payment or account is required to unlock its controls. It uses the same product ID as earlier editions and requires Stream Deck app 6.9+. Early access: physical-device and live-app acceptance remain pending.
