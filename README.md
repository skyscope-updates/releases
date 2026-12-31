# SkyScope updates

Signed update files for a hobby flight and weather display. The device checks `latest.json` once a day and asks before installing. To check by hand: **Settings → Version**.

Not for navigation, flying or safety decisions.

## What's new

### 0.2.5 (December 30, 2026)

**Faster**
- Connections stay open between downloads, and four things load at once.
- Flight details you tap load ahead of everything else.
- Radar pictures load three at a time.

**On the map**
- Every US town over 500 people, plus larger cities worldwide, appearing as you zoom in.
- About 6,400 airports.
- Labels no longer overlap.

**Fixed**
- Planes no longer vanish between refreshes when the backup flight feed is in use. Their positions are estimated until the next report, and the screen says "estimated".
- Saving the map to the memory card no longer stalls at 0%. It runs alongside everything else and shows a real count.
- Installing an update no longer flickers: the file downloads first, then the screen goes dark while it installs. You will see this from the update after this one, because 0.2.4 installs 0.2.5.
- The flight list title now reads FLIGHTS.

### 0.2.4

- Saves the whole US map to the memory card. Saved areas open without a download.

### 0.2.3

- Update button on the device, and a setting to turn the daily check off.
- Scrolling far no longer waits for old map downloads.
- Recent maps stay in memory.
- Oceans are dark instead of white.

### 0.2.2

- Pinch to zoom.
- Fixed the picture sitting too high on the screen.
