---
title: "How to Get Good Audio in Enterprise Live Streams: Microphones, Echo, Loudness, and Lip Sync"
seoTitle: "How to Get Good Audio in Enterprise Live Streams"
description: "Viewers tolerate a slightly soft picture, but not speech they cannot follow. This article walks through five stages—pickup, on-site and remote guests, mixing and loudness, encoding settings, and audio-video sync—covering how to choose microphones, avoid echo and feedback, keep loudness consistent, and check audio before going live."
pubDate: 2026-12-03
category: tutorial
tags: [live audio, microphones, echo cancellation, loudness, lip sync]
tldr:
  - "Most audio problems start at the source: microphones too far from the mouth, reverberant rooms, and PA sound leaking back in. Post-processing cannot fully fix them, so get pickup right first."
  - "When remote guests join through meeting software, keep the program feed from returning their own voice to them, or you get echo and feedback. Ask guests to wear headphones."
  - "Match levels by loudness (LUFS), not by peaks. Keep speech, video clips, and walk-in music consistent, and leave true-peak headroom."
  - "Before going live, use a test signal to check lip sync, left and right channels, and encoder settings, then listen once from the viewer side."
faq:
  - q: "Should an enterprise live stream use a lavalier or a handheld microphone?"
    a: "It depends on the scene. A lavalier suits a presenter who walks around or needs both hands for a demo. A handheld is easier for several people taking turns or for Q&A, because distance is easier to control. Conference microphones can work for a round-table discussion, but watch the mouth-to-mic distance and room reverberation. Whatever you choose, keep the microphone close to the source and test it before the show."
  - q: "What usually causes echo or howling feedback in a live stream?"
    a: "There are three common causes: sound from on-site PA speakers is picked up again by a microphone and loops (feedback); a remote guest hears their own voice in the return feed and their microphone picks it up again (echo); or the same voice enters the mixer by two paths, for example both directly and through meeting software. Fix them by reducing PA spill into microphones, sending remote guests a return without their own voice and asking them to wear headphones, and checking the signal routing for duplicates."
  - q: "How loud should a live stream be?"
    a: "Measure the whole program in LUFS with a loudness meter rather than watching only peak meters. In broadcasting, EBU R 128 targets -23 LUFS with true peaks no higher than -1 dBTP. Online streams are mostly heard on phones and laptops and can be set somewhat louder, but every segment within one event should stay consistent, and peaks still need headroom so encoding does not distort them."
  - q: "How do you troubleshoot audio and video being out of sync?"
    a: "First find out whether the problem is on the capture side or the playback side. Use a clapper or test signal and check a local recording. If the local recording is already out of sync, add audio delay compensation in the encoder or mixer. If the local recording is fine but viewers see a mismatch, check the encoder, transcoding, and player configuration. ITU-R BT.1359 describes detectable and acceptable ranges for sound-vision timing; sound arriving before the picture is usually easier to notice than sound arriving late."
sources:
  - title: "EBU R 128: Loudness normalisation and permitted maximum level of audio signals"
    url: https://tech.ebu.ch/publications/r128
  - title: "ITU-R BS.1770: Algorithms to measure audio programme loudness and true-peak audio level"
    url: https://www.itu.int/rec/R-REC-BS.1770
  - title: "ITU-R BT.1359: Relative timing of sound and vision for broadcasting"
    url: https://www.itu.int/rec/R-REC-BT.1359
  - title: "W3C Media Capture and Streams (echoCancellation / noiseSuppression / autoGainControl constraints)"
    url: https://www.w3.org/TR/mediacapture-streams/
  - title: "RFC 6716: Definition of the Opus Audio Codec"
    url: https://www.rfc-editor.org/rfc/rfc6716
related: [multicam-live-production, obs-streaming-settings, live-weak-network-optimization, webcast-vs-meeting]
---

In many enterprise live-stream reviews, the loudest complaints are about sound, not picture: a presenter whose level keeps jumping, echo when a guest dials in, a promo video that suddenly blasts, or lips and voice that do not line up. Viewers can accept a slightly soft image, but few will sit through a stream they cannot hear clearly.

> Most audio problems are decided at the source. A microphone too far from the mouth, a reverberant meeting room, or PA sound leaking back can be eased by noise reduction later, but not truly fixed.

Following the signal path, this article splits the sound of an enterprise live stream into five stages—pickup, on-site and remote guests, mixing and loudness, encoding settings, and audio-video sync—and ends with a pre-show checklist.

## 1. Pickup: keep the microphone close to the source

Pickup quality depends first on the distance between microphone and mouth. The farther away it is, the more room reverberation, air-conditioning noise, and keyboard clatter it captures, and the more hollow the voice sounds. Before buying a more expensive microphone, make sure it is close enough to the source.

| Microphone type | Good for | Watch out for |
|---|---|---|
| Lavalier | Presenters who move or need both hands for demos | Avoid spots where clothing or jewelry rubs; carry spare batteries |
| Handheld | Several speakers taking turns, Q&A, hosting | Remind speakers to keep a steady distance and not blow into it |
| Headset | Long lectures, energetic movement | More visible on camera; agree with the speaker in advance |
| Desk or conference mic | Small interviews, round-table discussions | Often too far from the mouth; keep room echo low |
| On-camera mic | Ambience, backup | Not suitable as the main speech microphone |

The room matters too. Glass walls, empty halls, and hard floors lengthen reverberation. Curtains, carpets, or moving the lectern away from reflective surfaces often help more than tweaking settings. Record 30 seconds of speech on site and play it back; you will quickly hear whether the problem is the microphone or the room.

## 2. On-site PA and remote guests: avoid echo and feedback

Enterprise events often serve an in-room audience and an online audience at once. The room needs reinforcement; the stream needs a clean program feed. The two collide in two main ways.

**Feedback (howling):** sound from the PA speakers is picked up by a microphone, amplified again, and loops. The usual remedies are to place speakers in front of microphones rather than behind them, lower monitor levels near the microphones, and use EQ to cut frequencies prone to feedback.

**Echo:** when a remote guest joins through meeting software or a co-streaming link, and the return feed sent to them contains their own voice, network delay brings that voice back through their microphone and the program hears an echo. The right approach is to send the guest a return without their own voice (often called mix-minus) and ask them to wear headphones. Browsers and meeting tools usually provide echo cancellation, noise suppression, and automatic gain control; in the W3C Media Capture specification these are the echoCancellation, noiseSuppression, and autoGainControl constraints. They help for a single remote speaker, but where a professional mixer is already in place, double processing can make speech sound muffled or pump up and down, so listen and decide whether to turn them on or off.

Also check the routing so that one voice does not reach the mixer by two paths—for example, a guest heard both through the meeting computer's audio interface and through the room PA picked up by a microphone. Two copies combine into comb filtering that sounds like talking through a tube. For overall routing at a multi-camera venue, see [multi-camera live production](/en/articles/multicam-live-production/).

## 3. Mixing and loudness: match levels in LUFS

A live stream usually mixes presenter speech, remote guests, promo videos, walk-in music, and cues. Watching peak meters alone rarely makes them sound equally loud, because perceived loudness does not track peak level.

A more reliable method is a loudness meter. ITU-R BS.1770 defines how to measure program loudness and true peak, in LUFS and dBTP. Building on it, EBU R 128 sets a broadcast target of -23 LUFS and recommends true peaks no higher than -1 dBTP. Enterprise streams are mostly heard on phones and laptops and can be set somewhat louder. What matters most:

- Within one stream, keep speech, video clips, and music at a consistent loudness so viewers never reach for the volume control at a transition.
- Process videos and music to the same target in advance instead of riding faders live to compensate.
- Put a limiter on the main output and leave true-peak headroom so the audio codec does not clip.
- Compress speech moderately to narrow the gap between quiet and emphatic passages, without squashing it so much that it sounds unnatural.

## 4. Encoding settings: sample rate, bitrate, and channels

Audio uses far less bitrate than video, so there is no need to economize here. A common setup is a 48 kHz sample rate with AAC and enough bitrate for a stereo program. If the program is mostly speech, mono is perfectly fine and avoids phase cancellation between left and right. Real-time interactive scenarios often use Opus, whose specification (RFC 6716) covers modes from narrowband speech to full-band music.

Two things deserve attention. First, the encoder's sample rate should match the audio interface and mixer; mixing 44.1 kHz and 48 kHz can cause gradual audio-video drift or crackling over a long run. Second, sound on only one channel is common, for example a microphone patched only to the mixer's left channel. Before going live, listen to each channel separately on headphones, or simply set speech to centered mono. For other encoder settings, see [OBS streaming settings](/en/articles/obs-streaming-settings/).

## 5. Audio-video sync: find which stage adds the delay

Sync errors usually start on the capture side: video passes through a switcher, capture card, and image processing that add a few frames of delay, while audio goes straight into the computer, so the sound runs ahead of the picture. ITU-R BT.1359 studies detectable and acceptable ranges for sound-vision timing; one conclusion is that sound arriving before the picture is easier to notice than sound arriving late.

Start with a local recording. Use a clapper, a hand clap, or a test signal with sync markers to see whether the local recording is already out of sync. If it is, add audio delay compensation in the encoder or mixer until they line up. If the local recording is fine but viewers see a mismatch, check transcoding and the player. Stalls and reconnects caused by network jitter are a different problem; see [optimizing live streams on weak networks](/en/articles/live-weak-network-optimization/).

## Pre-show audio checklist

- Test every microphone with the actual speaker; confirm distance, batteries, and a spare microphone.
- Remote guests are connected, wearing headphones, hear a return without their own voice, and there is no echo.
- Promo videos and music are processed to one loudness target, and the main output has a limiter.
- The encoder sample rate matches the audio interface, and left and right channels are correct or set to mono.
- A test signal confirms lip sync, with audio delay compensation added if needed.
- Join the stream from a separate phone as a viewer, wear headphones, and listen to a full segment to confirm the final result.

If the event is really a discussion where many people speak often, rather than a one-to-many presentation, the audio chain looks more like a video meeting; see [choosing between enterprise webcasts and video meetings](/en/articles/webcast-vs-meeting/).
