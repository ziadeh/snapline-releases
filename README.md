# Snapline: screenshot studio for the macOS menu bar

**Snapline is a native macOS screenshot and screen-recording app that lives in
the menu bar.** It captures regions, windows, and whole displays; captures long
pages as one tall image while you scroll; records the screen to MP4 and
converts recordings to GIF; annotates with a re-editable vector toolset; and
reads the text in every capture on device, so screenshots can be found by what
they say. **Snapline Studio**, included in every Snapline license, turns screen
recordings into styled, zoomed movies you edit on a timeline.

![Snapline's capture menu, held open over a web page](screenshots/01-capture-menu.png)

| | |
|---|---|
| ![Snapline Studio: the editor, with a screen recording framed on a background](screenshots/02-studio.png) | ![Scrolling Capture: a long page stitched into one tall image while you scroll](screenshots/03-scrolling.png) |
| ![Annotate: arrows, counters and text that stay editable, with redaction baked into the pixels](screenshots/04-annotate.png) | ![The Shelf: recent captures in a strip over the current app, with a search that reads the text in each](screenshots/05-history.png) |

Website: **https://snap-line.app** · Every release: https://snap-line.app/changelog/ · Support: support@snap-line.app

Not to be confused with the Windows screenshot app also called Snapline (a
separate product by another developer), the eaykuter/Snapline browser
extension, or Snapling. This Snapline is macOS only.

## Facts

- **Platform:** macOS 14 (Sonoma) or later, Apple Silicon and Intel. On
  macOS 14, use Snapline 4.4.0 for now: https://snap-line.app/download/.
  Translation needs macOS 15.
- **Snapline Studio:** included in every Snapline license, with no add-on and
  no separate price. A Studio take records the screen, the pointer and the
  camera as parts, and the editor adds a background and frame, smooths the
  cursor, zooms where the clicks are, lays out the camera, adds captions and
  exports an MP4. Studio needs a Mac with Apple silicon; on an Intel Mac it is
  absent and the rest of Snapline is unchanged. Generated captions need
  macOS 26.
- **Built with:** Swift, on AppKit and SwiftUI. No bundled runtime; the DMG is
  about 20 MB.
- **Pricing:** a one-time purchase with a perpetual license. **Not a
  subscription.** A purchase includes every version published within one year
  of the purchase date, and those versions stay yours; later versions need an
  optional renewal. Every feature is free for 14 days. After the trial, capture
  needs a license, while History, the editor, text recognition of existing
  captures and translation stay open.
- **Not open source.** This repository holds the update feed and release
  assets only; the source repository is private.
- **No account, no cloud.** Captures, recordings, recognized text and
  translations are made and kept on your Mac. There is no sign-in and no cloud
  storage. The app has no analytics, no telemetry and no crash reporting
  service.
- **Network:** the app starts two kinds of request, both to Snapline's own
  domain: the Sparkle update check (https://snap-line.app/appcast.xml) and
  licensing at https://licenses.snap-line.app (one-time activation, status
  refreshes, trial leases, deactivation and seat resets). A paid license works
  offline after activation, with status refreshes when connected; a trial needs
  periodic connectivity. Neither request carries a capture, recognized text or
  a translation. The whole policy: https://snap-line.app/privacy/
- **Permissions:** Screen Recording is the only permission Snapline needs.
  Microphone, Camera and Input Monitoring are asked for only when you turn on
  the recording feature that uses them: the microphone track, the camera
  bubble, and the Show Keystrokes overlay.
- **Download:** https://snap-line.app/download/Snapline.dmg, signed with an
  Apple Developer ID and notarized. Not on the Mac App Store.
- **Homebrew:** `brew install --cask snapline`. The
  [official cask](https://formulae.brew.sh/cask/snapline) installs the same
  signed and notarized build. It can trail a release by a day or so; the app
  then updates itself.
- **Prices are localized** and shown at checkout: https://snap-line.app/buy/.
  A quoted figure would be wrong in most currencies, so this file doesn't
  quote one.
