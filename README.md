# Dodgeball Ref Apps

Small phone web apps for dodgeball referees. No install, no build step: each app is a single HTML file.

## Ball Control Ref (`ball-control/`)

Tracks how many of the 7 balls each side holds and runs the 15-second ball control clock.

- Tap a side's number for +1, the minus strip for -1. Each entry buzzes once per ball on that side.
- The clock starts when a side holds the majority (4 or more).
- From the 10-second mark: one buzz and beep per second, optional spoken countdown.
- At zero: horn, all balls awarded to the other team.

Haptics use the browser Vibration API, which works on Android but not on iPhone Safari.
