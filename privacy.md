---
title: Phosphene Privacy Policy
description: "How Phosphene processes audio on your Mac and uses pictures you choose for Shows."
permalink: /privacy/
---

<p class="back"><a href="{{ "/" | relative_url }}">← Phosphene</a></p>

# Phosphene Privacy Policy

Effective date: 11 December 2026

Phosphene is a free music visualiser for Mac developed by Jan Vajda. It processes
audio on your Mac to draw visuals in time with the music. Phosphene does not send your audio,
screenshots, listening activity, or settings to the developer
or to a third party. It has no advertising, analytics, tracking, accounts, or
in-app purchases.

## System audio permission

Phosphene uses Apple's Core Audio taps to receive system audio from all apps or
from an app you choose. macOS asks for the “System Audio Recording” permission
the first time Phosphene starts listening.

Audio samples are held briefly in memory for analysis and visualization. They
are not saved as audio recordings. Phosphene does not record your microphone
or your screen.

All Sound includes everything your Mac plays, including other people’s
voices during calls. By default, Phosphene uses audio input activity
reported by macOS to detect calls and pause listening. You can turn off
Pause during calls in Settings.

Detection can take a moment and may miss calls that don’t use a microphone.
To keep call audio out, choose Audio → Pause Listening before joining or
select a separate music app. Selecting a browser includes all its tabs.

Analyse Music (Audio → Analyse Music) names the instruments and voices it
hears using Apple's built-in Sound Analysis, entirely on your Mac and only while
Analyse Music is shown. Nothing it hears or recognises is saved or sent.

You can stop listening in the Audio menu, quit Phosphene, or revoke its permission
to hear the sound in System Settings → Privacy & Security.

## Files stored on your Mac

Phosphene stores settings, your selected audio app's name and bundle identifier,
and visual-selection preferences.
The sandboxed app stores these files in its own container's Application Support
folder. Development builds may use the project folder or an explicitly selected
development location.

When you choose a folder in Generate Show, Phosphene lists the JPEG and
PNG images in that folder so you can select the ones you want. It does
not search inside subfolders.

For each Show, Phosphene saves the name and scene settings in its Application
Support folder. It also saves the location of each picture and a macOS
bookmark so it can open that picture again. Phosphene reads your pictures
without copying, changing, moving, deleting or uploading them. Deleting
a Show removes its settings and saved references to the pictures.

Use Settings → Open Settings Folder to find these files.
You can delete them in Finder; quitting the app before deleting settings prevents
later changes from saving them again. Removing the app's container deletes all
of its local settings.

## Diagnostics and external links

Phosphene does not automatically upload diagnostics. Developer tools, when
explicitly enabled in a development build, can write local logs, visual snapshots,
and audio-analysis measurements. macOS may separately collect crash reports or
usage information under your Apple privacy settings; Apple controls that service.

Opening the online privacy policy, help, or repository launches your browser.
GitHub and your browser may process connection information under their own
privacy policies. Phosphene does not embed GitHub tracking or send it any
audio. If you voluntarily open a GitHub issue, the information you post is handled
by GitHub and may be public. Do not include private recordings or sensitive data.

## Sharing, retention, and changes

Phosphene does not sell or share your data. Transient audio is discarded as the
in-memory buffer is overwritten or the app quits. Local settings remain until
you delete them. Any change to these practices will be
described here with an updated effective date.

## Contact

For privacy questions, [open an issue on GitHub](https://github.com/janosvajda/phosphene-site/issues).
You can ask a general question without attaching personal information.
