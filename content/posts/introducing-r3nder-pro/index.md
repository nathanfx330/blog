---
title: "Introducing R3nder Pro"
date: 2026-11-30
draft: false
---

Every time I boot my machine, I watch text pour onto the screen and scroll up out of sight. I get a little pit in my stomach. I’ve done enough VFX work to know somebody is going to ask me to fake that exact screen for a movie.

And why not? It looks cool.

{{< figure src="r3nder-boot-sequence.gif" alt="A failed boot opens a recovery console. An ASCII signal pulses as the menu selection moves to the backup volume and the progress bar fills." caption="Animated mockup of the recovery script below." width="750px" >}}

That look has become timeless. A cursor blinks. A line appears. A progress bar moves and then sits there a little longer than you expect. You can feel that something is happening and that it could go wrong. A few lines of text can carry that much suspense.

Animating terminal text is simple until you try to make it look like code is actually running. Some lines should fly by. Others need to stay long enough to read. When the machine stops, the pause has to feel like it’s waiting on something.

That’s what I built R3nder to do. **The script is the project.** My design rule was that every choice about the sequence had to be expressible in the script. R3nder interprets those instructions frame by frame, from a pause in the terminal to a window opening or a cut in the footage. The GUI grew out of that language.

## From Pygame to Flutter

R3nder started as a Pygame prototype. It was a great place to start. I could get a terminal on screen, change the timing, and see what it did to the shot. I eventually ported it to Flutter. R3nder Pro builds on that version with a video editor.

I built on work I’d done for Ananogram, an audio visualizer with a name I regret because who remembers how to spell it? Audio visualization is one of those things post-production tends to neglect. After Effects gives you a few more looks than Fusion. I find both slow, and I’m rarely happy with what either gives me.

Ananogram started out exporting one frame per second. I spent days getting it to 24, which meant a minute of video rendered in about a minute. I was proud of that, and I carried what I learned about rendering into R3nder.

## Go do this. Go to that.

I found the rhythm of R3nder by writing templates and adding behaviors line by line. Type this. Wait a beat. Clear the screen. Move the selection. COBOL was a bit of an inspiration. I liked how much you could understand just by reading the words on the page. I wanted to read a R3nder script and picture what would happen on screen.

```text
[SPEED:3]
CHECKING PRIMARY VOLUME...
[PAUSE:24][RED]CHECKSUM MISMATCH[NORMAL]
[PAUSE:36]
[WIPE]RECOVERY CONSOLE
[SPRITE:recovery-scan.txt:4]
[REGION:retry]> RETRY PRIMARY[/REGION]
[REGION:backup]> BOOT FROM BACKUP[/REGION]
[SELECT:retry:126,199,145][PAUSE:24]
[SELECT:backup:126,199,145][PAUSE:30]

VERIFYING BACKUP...
[BAR:22:72:█:░:NONE]
[PAUSE:18]

[SPRITE_OFF:recovery-scan.txt][GREEN]SYSTEM READY[NORMAL]
```

When the checksum fails, `WIPE` clears the screen and the recovery console comes up. The sprite is a small ASCII signal monitor labeled **BACKUP LINK**, with peaks that slide across a row of dots. Each drawing holds for four frames. The sprite keeps cycling as the highlight moves and the progress bar fills. Just before `SYSTEM READY` starts typing, `SPRITE_OFF` stops the animation and leaves the current drawing on screen.

R3nder runs at a fixed 30 frames per second, so `[PAUSE:30]` leaves the backup option highlighted for a second before verification begins. The sprite is a plain text file with `[FRAME]` between drawings. It goes in the workspace’s `sprites/` folder. [Download recovery-scan.txt](recovery-scan.txt)

Menus were where I got overconfident. `SELECT` can highlight lines that are already on screen. When I wanted to bring the same menu back later, I figured I could just paste it in again and change which item was selected. That got old fast. So I defined the menu once and gave each selection state a name. The state works like a variable in the template. Change it once and the change takes effect wherever the template calls it up.

```text
[DEF_MENU:boot]
[ITEM:normal]NORMAL START[/ITEM]
[ITEM:recovery]RECOVERY MODE[/ITEM]
[/DEF_MENU]
[MACRO_CFG:first:normal:0,255,0:0]
[MACRO_CFG:second:recovery:0,255,0:1]

[CALL:boot]
[MENU_STATE:boot:first]
[PAUSE:30]
[MENU_STATE:boot:second]
```

A `MACRO_CFG` line gives the state its name, picks the item to highlight, sets the highlight color in RGB, and gives it a blink count. `0` holds the highlight steady. `1` blinks it once. `CALL` draws the menu, and `MENU_STATE` applies the named selection where it belongs in the sequence. I can change what either state selects from the Menu Controller on the app’s main screen.

## How the editor knows where you are

The scene engine is deterministic. Given the same script, assets, and settings, it can get back to the same state at a given frame. The same letters have been typed, the same menu item is highlighted, and the sprite is on the same drawing. When I scrub backward, the engine can reset and run forward to the frame I asked for without waiting through the scene in real time.

That gave me a way to build the GUI around the script. The editor records which line the engine has reached at each frame. Click the line that selects **BOOT FROM BACKUP** and the preview jumps to that part of the shot. Drag the playhead and the editor highlights the corresponding line as you scrub. I can start with the text when I know what I want to change, or with the picture when I can see that something feels off.

### False Green

In *False Green*, a woman calls dispatch from outside a locked warming center. On Mara’s screen, all eight centers are green. She sends the caller two blocks west to Mercer. That door is locked too.

```text
ORDER RECEIVED     02:12:00
RELAY QUEUE        ACCEPTED
DASHBOARD          [GREEN]OPEN[NORMAL]
[PAUSE:52]
[YELLOW]SITE RECEIPT       MISSING[NORMAL]
[PAUSE:76]
```

I hold on **OPEN** for nearly two seconds before the missing receipt appears. That gives you time to read the green status and take it at face value. The server acknowledged the order. Maple never got it.

{{< figure src="false-green-editor.png" alt="False Green in Text mode, with the script on the left, Maple’s event history on the right, and the frame scrubber below." caption="False Green paused at frame 874 in the Windows editor." width="750px" >}}

The script opens a gallery for the first camera check and another after Mara sends a crew to Maple. When the crew calls back to say the woman is inside, Maple goes green again with **VERIFIED** beside it. Mara’s last line is “Leave those seven gray.”

### Calling Wren

I made another sequence about a terminal exchange with a space station called Wren. The recording shows **TEXT** mode, with the script on the left and the terminal preview on the right. The console selects **STAR TRACKER** and shows when the uplink was sent, when an answer is due, and when Wren reaches the horizon.

Those last two times do a lot of work. You know when you should hear back, and you know how much time you have. The terminal can sit there with a blinking cursor and you’re still watching it.

{{< youtube id="AeuDn-kMgdA" title="R3nder Pro Text Animation Sequence" >}}

[Watch the Wren sequence on YouTube (2:38)](https://www.youtube.com/watch?v=AeuDn-kMgdA)

## Node Mode

The script ribbon, the strip above the playback controls, shows how much time each part of the sequence takes. Its color-coded blocks let me scan the sequence at a glance. A long hold gets a wide block. Double-click a block and it opens in **Node Mode**, where the tags in the template become forms with input fields.

Here, `[SPEED:4]` becomes a control set to four characters per frame. Change the number and R3nder writes it back into the tag. The rest of the script keeps its comments, spacing, and ordering.

{{< figure src="false-green-node-mode.png" alt="False Green in Node Mode, with the SPEED node selected and its four-characters-per-frame setting open." caption="The SPEED tag as an editable control in Node Mode." width="750px" >}}

I made a deliberate exception for photo captions. In R3nder, I click a photo in the contact sheet to edit its caption and credit and choose whether to show the label. Those settings live in a `.r3nder_captions` file alongside the images. When I reuse the folder in another script, the captions and credits are already there. The script still decides where the photo appears and how long it stays on screen.

## Portable workspaces

When I first used Maya back in ’07, baking an absolute directory path into a scene file felt restrictive for a creative program. We had a whole operating system for organizing and linking files. With more experience, I saw what that meant in practice. I could bring all the files to another machine and still have a scene looking for them in the old directory.

A R3nder workspace is a folder with a place for its images, fonts, sprites, audio, and video. The script is saved separately as a template. When it asks for `video/camera.mp4`, R3nder looks for that path inside the active workspace. I can bring the workspace and template to another machine and open the workspace wherever I put it. I can also spin up a new project by opening a fresh workspace and reusing the template with different assets at the same relative paths. A little structure up front saves a lot of time later.

## Asset Manager

I open the Asset Manager with **ASSETS** on the main screen. It checks the script against the active workspace and shows which files it found, which are missing, and what’s sitting in the workspace without being used.

{{< figure src="r3nder-pro-main.png" alt="R3nder Pro’s Windows main screen with typography, framing, and audio controls above the ASSETS, EDIT, PREVIEW, and BAKE buttons." width="750px" >}}

In *False Green*, the script calls for a desktop background and two camera galleries. The `#NEEDS` lines say how many images each gallery should contain. Before I bake, I can see that the background is present, the first gallery has its one image, and the field check has all three.

{{< figure src="false-green-asset-manager.png" alt="The False Green Asset Manager shows the background and both galleries resolved, with gallery counts of 3 OF 3 and 1 OF 1." caption="All three asset references resolve in the False Green workspace." width="750px" >}}

If an asset is missing, I can import it from there into the folder the script expects. I can also drop a file straight onto an asset field in Node Mode, and R3nder copies it into the workspace and updates the reference. For a folder of images, the node shows a contact sheet so I can see what I’m working with. [R3nder Pro language reference](https://github.com/nathanfx330/R3nder-Pro/blob/main/docs/REFERENCE.md)

## I put a video editor inside the text editor

While I was getting real footage to play in R3nder, I made a strange design choice. I decided to build a video editor inside the text editor.

It took a month longer than I wanted. It was fantastic.

Picture the three tabs in the editor screenshots. **TEXT** is where I write the template, **NODES** gives me controls for the same instructions, and **EDIT** opens a timeline for cutting footage. Building that third room felt like making a little Shotcut inside R3nder. It’s a program inside the program, with the cuts written in the same language as the rest of the template.

The EDIT room deserves its own write-up. I’m saving the video demo of that room for that post.

An `EDIT` is a named video sequence. I can import footage, trim a clip, split it at the playhead, move it to a second track, or add a crossfade. Here’s what a simple edit called `camera` looks like in the script.

```text
[EDIT:camera]
  [TRACK:V1]
    [CLIP:feed:video/camera.mp4:0:120:90:1]
    [/CLIP]
  [/TRACK]
[/EDIT]
```

The clip named `feed` starts at frame zero of the edit, begins reading the media at source frame 120, and runs for 90 project frames at normal speed. When I trim or move the clip in the visual editor, R3nder writes the new timing back into the script.

`STRUCT` is where I put that sequence into the presentation. Here the terminal types a few lines, opens a window on a simulated desktop, plays the edit inside it, then returns to the terminal and keeps typing.

```text
Searching for camera feed...
Feed located.
[PAUSE:30]
[STRUCT:EDIT.camera]
Feed closed.
Returning to standby.
```

I can put `EDIT.camera` in a window here and call up the same edit fullscreen later by adding `:FULL` to the next placement. If I want two angles at once, a `MOSAIC` lets me put whole edits into panes. I can start them side by side and bring one fullscreen at a specific frame.

I can give the viewer context while the footage plays. A `CARD` can put a name and portrait over the picture. A `SIDECARD` can place that information beside the video. A `DOSSIER` can start with a profile and open into a gallery of related images while the footage keeps playing. [Structural composition reference](https://github.com/nathanfx330/R3nder-Pro/blob/main/docs/STRUCTURAL_COMPOSITION.md)

## Where MLT Player fits

R3nder Pro is where I first got the MLT media framework working. That work became the foundation for MLT Player, which I built later but wrote about first. [Introducing MLT Player](/posts/introducing-mlt-player/)

I use MLT Player alongside Redleaf, my transcript and media research tool, to go from a phrase in a transcript to an exact frame I can inspect and bookmark. [Redleaf on GitHub](https://github.com/nathanfx330/redleaf)

In R3nder Pro, the script and the project clock determine which source frame belongs on screen, and MLT decodes it. Preview and **BAKE**, the command that renders the finished video, use that same project timing. The pause I spent all that time getting right is the pause that goes into the render.

[R3nder Pro on GitHub](https://github.com/nathanfx330/R3nder-Pro) · [Language reference](https://github.com/nathanfx330/R3nder-Pro/blob/main/docs/REFERENCE.md) · [Windows port](https://github.com/nathanfx330/r3nder-pro-windows) · [MLT Player on GitHub](https://github.com/nathanfx330/MLT-Player)
