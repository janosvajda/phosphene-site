---
layout: help
lang: en-GB
title: Phosphene Help
description: "Choose a visual, make a Show with your pictures, use a projector and get help with audio and playback in Phosphene for Mac."
permalink: /support/
---

<h1 id="phosphene-help" tabindex="-1">Phosphene Help</h1>

Phosphene turns the music playing on your Mac into moving pictures in real time.

<nav class="help-topics" aria-label="Help topics">
  <a href="#getting-started">Getting started</a>
  <a href="#visuals">Visuals</a>
  <a href="#shows">Shows</a>
  <a href="#windows-and-displays">Windows and displays</a>
  <a href="#audio">Audio</a>
  <a href="#settings">Settings</a>
  <a href="#keyboard-shortcuts">Shortcuts</a>
  <a href="#troubleshooting">Troubleshooting</a>
  <a href="#getting-help">Get help</a>
  <a href="#privacy">Privacy</a>
</nav>

<div class="cards help-examples">
  <div class="card">
    <h2>What is a visual?</h2>
    <img class="shot" src="{{ "/assets/screenshots/waveform-silk.jpg" | relative_url }}" width="960" height="600" alt="Waveform-Silk forms a ring of pink ribbons against a black background.">
    <p>Phosphene uses mathematical formulas to draw each visual in real time, without stored images or bitmaps. The movement follows the rhythm and dynamics of any kind of music.</p>
    <a href="#visuals">Choose a visual <span aria-hidden="true">→</span></a>
  </div>
  <div class="card">
    <h2>What is a Show?</h2>
    <img class="shot" src="{{ "/assets/screenshots/show-red-sail.jpg" | relative_url }}" width="640" height="360" alt="The same pink ring surrounds a red sailboat on a mountain lake.">
    <p>A Show is a sequence of scenes you create and save. Each scene pairs one of your pictures with a visual. Here the pink ribbons from Waveform-Silk move over a photo of a sailboat.</p>
    <a href="#shows">Make a Show <span aria-hidden="true">→</span></a>
  </div>
</div>

<div id="what-you-need"></div>

<h2 id="getting-started" tabindex="-1">Getting started</h2>

Phosphene 1.6.0 requires a Mac with Apple silicon and macOS 14.2 or later.

1. Play music in your usual app and open Phosphene.
2. When macOS asks, allow **System Audio Recording**. Phosphene uses the
   sound to draw the visuals. It never saves the audio or records your
   screen or microphone.
3. Press **Command + B**. Choose **Visuals** to explore the built-in visuals or
   **Shows** to combine them with your own pictures.

When there’s no music, a white line gently brightens and dims while
Phosphene waits for sound. After a few seconds, a message below the
line tells you what to check.

<div id="choosing-visuals"></div>

<h2 id="visuals" tabindex="-1">Visuals</h2>

Click **Visuals** in the title bar or press **Command + B** to browse all 89 visuals.
Phosphene remembers which ones you’ve ticked, even after you quit.

- Click a name to play that visual now, even if its box is unticked.
- Ticking a visual adds it to the rotation and plays it straight away.
  This ends any Show in progress.
- Use **All Visuals** to select or clear the whole list.
- Press **Space** to skip to the next visual or **Left Arrow** to go back.
  You can revisit the last 20 visuals.

Press **Esc** or click the picture to close the list. With VoiceOver or
Keyboard Navigation on, use **Tab** to move through the list and
**Space** to tick or untick a box.

By default, most visuals play for 20–40 seconds, Generative for 25–50
seconds and the four Pen Paper Ink visuals for 30–60 seconds. Phosphene
may wait a little longer for the next beat.

<h3 id="pinning-a-visual" tabindex="-1">Pinning a visual</h3>

To keep one visual on screen, press **P**. Press **P** again to resume
automatic changes. You can also right-click a name and choose **Play and Pin**.

If you switch visuals while pinned, the pin moves to the new visual.
When you reopen Phosphene, your pinned visual starts with the music
if it’s still ticked. Only individual visuals can be pinned.

<h3 id="adjusting-a-visual" tabindex="-1">Adjusting a visual</h3>

Choose **Visuals → Adjust Visual** (**Command + J**) or click the sliders
in the bottom-right corner when available. The controls depend on the
visual. Try changing the colours or line thickness.

Press **Esc** or **Command + J** to close the panel. In **Visuals**, you can
also click the picture outside the panel. Your changes last until you
quit or click **Reset**.

<h2 id="shows" tabindex="-1">Shows</h2>

Prepare a sequence of pictures and visuals for a DJ set, gig or party.
Play it on your Mac or [use a projector or TV](#use-a-projector-or-tv).
You can save up to **10 Shows**, each with a maximum of **50 scenes**.

<h3 id="generate-a-show-from-images" tabindex="-1">Generate a Show from images</h3>

<div class="feature">
  <a href="{{ "/assets/screenshots/show-pictures.jpg" | relative_url }}">
    <img class="shot" src="{{ "/assets/screenshots/show-pictures.jpg" | relative_url }}" alt="View the Generate Show screenshot with five pictures selected." width="660" height="510" loading="lazy">
  </a>
  <div>
    <h4>1. Choose your pictures</h4>
    <p>Choose <strong>Visuals → Generate Show…</strong>. Select your pictures or a folder, then click <strong>Continue</strong>. You can use up to 50 JPEG or PNG files, each up to 10 MB and 50 megapixels.</p>
    <p>If you choose a folder, Phosphene lists the first 1,000 pictures in filename order and skips subfolders. Select the pictures you want and click <strong>Generate Show</strong>.</p>
  </div>
</div>

<div class="feature">
  <a href="{{ "/assets/screenshots/show-editor.jpg" | relative_url }}">
    <img class="shot" src="{{ "/assets/screenshots/show-editor.jpg" | relative_url }}" alt="View the Show editor screenshot with the red sailboat selected as scene 3 of 5." width="1024" height="640" loading="lazy">
  </a>
  <div>
    <h4>2. Arrange the scenes</h4>
    <p>Phosphene creates one scene per picture in filename order. It picks a visual and two image effects at random for each scene.</p>
    <p>Drag scenes to reorder them. To name a scene, select it and type in the <strong>Scene name</strong> field below the preview.</p>
    <p>In the menu beside <strong>Scenes</strong>, choose <strong>Duplicate Scene</strong>, <strong>Move Earlier</strong> or <strong>Move Later</strong>. The minus button (<strong>Delete Scene</strong>) removes the selected scene.</p>
  </div>
</div>

<div class="feature">
  <a href="{{ "/assets/screenshots/show-red-sail.jpg" | relative_url }}">
    <img class="shot" src="{{ "/assets/screenshots/show-red-sail.jpg" | relative_url }}" alt="View the scene preview with Waveform-Silk over the sailboat photo." width="640" height="360" loading="lazy">
  </a>
  <div>
    <h4>3. Try it with music</h4>
    <p>Click <strong>Preview in Main Window</strong>. Play a song to see how the visuals respond, or rehearse timed changes in silence. Click <strong>Back to editor</strong> and name your Show.</p>
    <p>Clicking <strong>Save</strong> normally starts the Show at Scene 1. Anyone watching a screen that mirrors the main window will see it too.</p>
  </div>
</div>

To add pictures one at a time, choose **Visuals → New Show…**. Click
**Choose Image…**, pick a visual and use the plus button to add another scene.

<div id="image-effects-in-a-show"></div>

### Customise a scene

- Choose one of 37 visuals that leave room for your picture. Click the
  sliders button (**Adjust visual in preview**) beside **Visual**. Click
  **Back to editor** and **Save** to keep your changes. Adjustments with
  **Command + J** during playback are temporary.
- Under **Placement**, choose **Fit** to show the whole picture, **Fill**
  to crop it to the screen or **Stretch** to change its proportions.
  Use **Dim image** to make the visual stand out.

<details class="help-question">
  <summary>Set the timing and transition for one scene</summary>
  <p>Set <strong>Next scene after</strong> and <strong>Transition</strong> at the top of the editor for the whole Show. Below the preview, choose <strong>Same as Show</strong> to use those settings or change either one for this scene only.</p>
  <p>Under <strong>Next scene after</strong>, pick a time or choose <strong>Custom…</strong> to enter a duration from 10 seconds to 10 minutes. Choose <strong>Manually</strong> to wait for your cue.</p>
  <p>Use <strong>Comes on with</strong> to choose how the scene appears. Pick <strong>Quick cut</strong>, <strong>Short fade</strong> or <strong>Slow fade</strong>.</p>
</details>

<details class="help-question">
  <summary>Add, reorder or repeat image effects</summary>
  <p>To animate the picture behind the visual, click <strong>Add Effect…</strong> under <strong>Image Effects</strong>. Each scene can have up to 10 effects.</p>
  <p>Effects play one at a time from top to bottom. Select an effect to adjust its settings or use the up and down arrows to move it.</p>
  <p>To repeat the sequence, set <strong>Repeat All</strong> to <strong>After</strong>. Choose a delay of 0 to 120 seconds between the last effect and the first.</p>
</details>

### Playing a Show

To play a saved Show, press **Command + B**, open **Shows** and click its name.
Only one Show can play at a time, even if you have several windows open.

- To change scenes **as you perform**, leave **Next scene after** on
  **Manually**. Use the **Right Arrow** and **Left Arrow** keys or a presentation clicker. Press
  **1** to **9** to jump to one of the first nine scenes.
- To **play on a loop**, choose a time under **Next scene after** in
  the editor and select **Back to Scene 1** under **After last scene**.
  A scene set to **Manually** will still wait for you.

In a saved Show, the timer pauses during silence and while **Analyse Music**
is open. When the timer runs out, Phosphene waits up to two seconds for a beat.

Press **S** (**Stop**) to fade to black and pause the timer. Press **S**
again to resume. Phosphene keeps the display awake throughout the Show,
even while the screen is black.

To control the Show from another app, hold **Control, Option and Command**
and press **Right Arrow**, **Left Arrow**, **1** to **9** or **S**. For a reminder
of the playback keys, click **Shortcuts** in the Show editor.

To end the Show, choose a visual in the **Visuals** tab.

### Changing or deleting a Show

On the **Shows** tab, right-click a Show’s name and choose **Edit…** or
**Delete…**. You can also use the pencil or bin under its name.
Phosphene remembers where your pictures are. If they’re on
an external drive, connect it before the event. Deleting a Show leaves
your pictures untouched.

<h2 id="windows-and-displays" tabindex="-1">Windows and displays</h2>

Press **F** to enter full screen and **Esc** to leave it. Choose
**Window → Keep on Top** to keep Phosphene above other windows.

<h3 id="use-a-projector-or-tv" tabindex="-1">Use a projector or TV</h3>

1. Connect the projector or TV to your Mac.
2. Open **System Settings → Displays**, select the projector or TV and
   set **Use as** to **Extended display**.
3. In Phosphene, choose **Window → New Window → Same as Main Window**
   or press **Shift + Command + N**.
4. Drag the new window onto the second display and press **F** for full screen.

Your audience sees the visual or Show while you keep your music app
and controls on your Mac.

### More windows

Open up to four extra windows from **Window → New Window**. Choose
a different visual for each or **Same as Main Window** to mirror the
main picture. A Show plays in the main window and its mirrors.

Right-click an extra window to change its visual. Mirroring uses less
power than drawing a different visual in each window.

<div id="preview-a-phone-or-video-size"></div>

### Resize the main window

Leave full screen and click **Resize** in the title bar or choose
**Window → Resize**. Only the main window changes.

- Choose **Portrait** (9:16), **Square** (1:1) or **Landscape** (16:9).
- Choose an **iPhone** or **Android** model to preview its screen shape.
  **Portrait** and **Landscape** then rotate that phone.
- Choose **Video Sizes** for a specific resolution. Phosphene scales
  the preview down if it won’t fit on your display.

**Adaptive** rearranges the visual to fit the window. **Fit** shows the
whole 16:9 picture with margins. **Crop to Fill** trims the edges to
fill the window. Your choice carries over when you switch sizes.

Choose **Restore Previous Size** (**Command + 0**) to return to the size and
position the window had before you chose the first preset. This works
even if you’ve tried several sizes.

**Phosphene Default** sets the picture area to 1024 × 576.

<div id="choosing-what-phosphene-listens-to"></div>

<h2 id="audio" tabindex="-1">Audio</h2>

By default, **Audio → All Sound** follows everything playing on your Mac.
To follow just your music player, open it and choose its name in the
**Audio** menu. The window title shows your audio source. Phosphene
uses the same source the next time you open the app.

Choose **Audio → Pause Listening** to stop listening. Choose
**Resume Listening** to start again.

### Supported apps

You can select Apple Music, Spotify, TIDAL, Deezer, Amazon Music, VLC,
Safari, Google Chrome or Firefox. Selecting a browser includes all its tabs.

The menu lists supported apps that are open. If you close the selected
app, Phosphene waits for you to reopen it. For other apps, including DJ
software, use **All Sound**.

### Paused during a call

Phosphene pauses when it detects a call and resumes afterwards. Dictation
or another app using the microphone can also trigger a pause. To keep
the visuals running, turn off **Pause during calls** in Settings.

Call detection can miss calls. To keep a conversation out of the visuals,
choose **Audio → Pause Listening** before joining.

<h3 id="analyse-music" tabindex="-1">Analyse Music</h3>

Choose **Audio → Analyse Music** (**Option + Command + A**) to see what Phosphene hears.

- **Instruments** shows the voices and instruments macOS recognises.
  The line under each name shows how confident it is. It can miss
  instruments in a busy mix.
- **Spectrum** shows the strength of each frequency, from bass to treble.
- **Sound** shows the tempo, beat, loudness, pitch and stereo width.
  Tempo can take a few bars to appear.

Press **Esc** to return to the visual or Show where you left it.

<h2 id="settings" tabindex="-1">Settings</h2>

Open **Phosphene → Settings…** (**Command + comma**). Click **Save** to apply changes.

- Lower **Visual quality** or **Frame rate** to reduce power use.
  Higher quality gives a sharper picture. Higher frame rates smooth out motion.
- Use **Each visual stays** to set the usual time between automatic
  changes. Shows have their own timers.
- Turn on **Gentler effects** to reduce flashes and sudden movement.
  Some flashes remain. This setting cannot guarantee safety for
  photosensitive viewers.
- **Pause during calls** is on by default.
- Choose **Reset Defaults** and click **Save** to restore the original
  settings. **Open Settings Folder** shows the files in Finder.

<div id="keys"></div>

<h2 id="keyboard-shortcuts" tabindex="-1">Keyboard shortcuts</h2>

Mac menus use **⌘** for Command, **⇧** for Shift, **⌥** for Option and **⌃** for Control.

<table aria-labelledby="keyboard-shortcuts">
  <thead>
    <tr><th scope="col">Action</th><th scope="col">Keys</th></tr>
  </thead>
  <tbody>
    <tr><th scope="row">Open or close the visual list</th><td>Command + B</td></tr>
    <tr><th scope="row">Next visual or scene</th><td>Space, Right Arrow, Page Down or Command + N</td></tr>
    <tr><th scope="row">Previous visual or scene</th><td>Left Arrow, Page Up or Command + left bracket</td></tr>
    <tr><th scope="row">Pin or unpin a visual</th><td>P or Command + P</td></tr>
    <tr><th scope="row">Adjust a visual</th><td>Command + J</td></tr>
    <tr><th scope="row">Jump to a scene in a Show</th><td>1 to 9</td></tr>
    <tr><th scope="row">Fade to black or bring the picture back</th><td>S</td></tr>
    <tr><th scope="row">Enter or leave full screen</th><td>F or Control + Command + F</td></tr>
    <tr><th scope="row">Close the list or leave full screen</th><td>Esc</td></tr>
    <tr><th scope="row">Mirror the main window</th><td>Shift + Command + N</td></tr>
    <tr><th scope="row">Restore the window size and position from before the first preset</th><td>Command + 0</td></tr>
    <tr><th scope="row">Analyse Music</th><td>Option + Command + A</td></tr>
    <tr><th scope="row">Open Settings</th><td>Command + comma</td></tr>
    <tr><th scope="row">Close the front window</th><td>Command + W</td></tr>
    <tr><th scope="row">Quit Phosphene</th><td>Command + Q or close the main window</td></tr>
  </tbody>
</table>

If **Swipe between pages** is on in System Settings, swipe left over
the picture for the next visual or scene and right for the previous one.

<div id="if-something-does-not-work"></div>

<h2 id="troubleshooting" tabindex="-1">Troubleshooting</h2>

<details class="help-question">
  <summary>I see a white line or the visuals aren’t moving</summary>
  <p>Check the message below the white line. It tells you what Phosphene is waiting for.</p>
  <ol>
    <li>Play a song and check that the player is unmuted. If the title says <strong>Silent</strong>, Phosphene is receiving silence from the selected app.</li>
    <li>Choose <strong>Audio → All Sound</strong> or select the app playing the music. If listening is paused, choose <strong>Audio → Resume Listening</strong>.</li>
    <li>Press <strong>Command + B</strong>, open <strong>Visuals</strong> and tick at least one visual.</li>
    <li>Choose <strong>Audio → Retry Listening</strong>. If macOS hasn’t asked for permission, choose <strong>Audio → Audio Permission…</strong>.</li>
  </ol>
  <p>You can also allow Phosphene in <strong>System Settings → Privacy &amp; Security</strong> under <strong>Screen &amp; System Audio Recording</strong>. Check <strong>System Audio Recording Only</strong>, then quit and reopen Phosphene. Some protected videos block audio capture.</p>
</details>

<details class="help-question">
  <summary>A Show or picture is missing</summary>
  <p>If a saved Show is missing, close and reopen the <strong>Shows</strong> tab to reload the list.</p>
  <p>If a picture is missing, the scene can still play its visual. Reconnect the drive or edit the scene and click <strong>Choose Image…</strong>. Every scene needs a picture Phosphene can open before you can save the Show again.</p>
</details>

<details class="help-question">
  <summary>An extra window says “not enough memory”</summary>
  <p>Close any extra windows you don’t need. Right-click the affected window and choose the visual again. You can also close every extra window using that visual and reopen it from <strong>Window → New Window</strong>.</p>
</details>

<details class="help-question">
  <summary>Phosphene runs slowly or uses too much power</summary>
  <p>Lower <strong>Visual quality</strong> or <strong>Frame rate</strong> in Settings. If several screens need the same picture, use <strong>Same as Main Window</strong>.</p>
</details>

<h2 id="getting-help" tabindex="-1">Getting help</h2>

Choose **Help → Report a Problem…** or [report a problem on GitHub](https://github.com/janosvajda/phosphene-site/issues).

Include your Mac model, macOS version, Phosphene version and what happened.
You can find the version under **Phosphene → About Phosphene**. Reports
are public, so leave out personal details and recordings.

<h2 id="privacy" tabindex="-1">Privacy</h2>

Phosphene analyses audio on your Mac. It never saves or sends the audio.
Read the [privacy policy]({{ "/privacy/" | relative_url }}) or choose
**Help → Privacy Policy…** in the app.

<nav aria-label="Page navigation">
  <a href="#phosphene-help">Back to the top</a>
  <a href="{{ "/" | relative_url }}">Phosphene home</a>
</nav>

---

Phosphene and all built-in visuals and artwork © 2026 Jan Vajda. All rights reserved.
