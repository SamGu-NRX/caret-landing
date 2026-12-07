# Progress snapshot: caret-landing (20261207)

The local checkout `~/Programming Projects/kgu-continuation/caret-landing` was removed on 2026-12-07 to free disk space on Sam's Mac, after everything in it was pushed here. This file records where the work stood.

## What it is

Caret landing page: A one-page static site for [Caret](https://github.com/theodorexli/hackathon-2026-09-19),
a Mac assistant that proposes a next step from whatever is on your screen and
waits for you to accept it. This repository is vendored into Caret as a Git
submodule at `sites/landing`.



## State

- Checkout branch: `kgu-arrival-660` at `02cb719f0d`
- Snapshot branch: `archive/progress-20261207-caret-landing` (HEAD plus the uncommitted work listed below)
- Last commits:
- 02cb719 2026-10-08 fix: clear kgu.one's arrival dots over 660 ms instead of 320
- 214d991 2026-10-07 Merge pull request #1 from SamGu-NRX/kgu-continuation
- b6d5f56 2026-10-07 fix: wait for a replacement picture still loading on the first screen
- 9adfed1 2026-10-07 fix: one readiness check at a time; wait for text where paints are not reported
- a3c05a0 2026-10-07 fix: wait for the first screen an app renders; keep the click's place; shorter comment
- 6804003 2026-10-06 fix: resume kgu.one's dots from the frame the browser held
- f718644 2026-10-06 fix: carry kgu.one's dot field and the click's time
- 36f025e 2026-10-06 fix: no dots on a page that starts hidden, or after a stall

The working tree was clean; nothing uncommitted was captured.

Git-ignored files that can't be rebuilt (.env files, local data) were copied to `~/MacSetup/worktree-leftovers-20261207/caret-landing` on the Mac. They are not on GitHub or Drive.

## What's left

Nothing recorded beyond the commits above.

## How to resume

```sh
git clone git@github.com:SamGu-NRX/caret-landing.git "$HOME/Programming Projects/kgu-continuation/caret-landing"
git -C "$HOME/Programming Projects/kgu-continuation/caret-landing" checkout archive/progress-20261207-caret-landing
```

Then copy the kept ignored files back: `cp -R "$HOME/MacSetup/worktree-leftovers-20261207/caret-landing/." "$HOME/Programming Projects/kgu-continuation/caret-landing/"`, and reinstall dependencies.

## Thread

No T3 thread was found for this checkout.
