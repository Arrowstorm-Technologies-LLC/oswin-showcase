# Engineering rigor and releases

## Tests

- **Server: 10,474 automated tests passing** (9 skipped), per the last check run posted on a pull request
  (2026-12-17), across about 290 test modules.
- **Apps:** around 1,860 JVM unit tests plus Android lint and screenshot tests, across roughly 200 test files. The
  suites run under all three theme packs, and the personal theme's screenshots were confirmed
  pixel-identical after the neutral theme landed.
- **Cross-repository vectors.** The phone protocol and the rank table are tested on both sides against shared vector
  files, so the server and the apps cannot drift unnoticed.
- **A frozen prompt surface.** The assembled system prompts are snapshot-tested.
- **Benchmarks** for the latency-critical paths (wake word, speech to text, turn-taking, the talker, streaming
  speech), run before and after changes.

## CI and pull requests

- **Check runs on every pull request.** Test results are posted on the pull request's head commit through the GitHub
  Checks API (check name "oswin tests", with pass and fail counts and the names of any failing tests), authored by a
  dedicated GitHub App identity rather than a personal login.
- **Agent workflow.** Every change is made in its own worktree and branch, tested before merge, and merged by the
  agent that owns the pull request; the machinery's guard rails wait for the owner, and a fingerprint at deploy is the
  final failsafe (see [Agents](agents.md)).
- **Locked-down tooling.** The GitHub wrapper agents use has fixed paths and no run-time overrides, and can create
  only private repositories.

## Deploys and releases

- **Signed deploys.** The phone verifies the raw commit it is asked to approve; hosts verify the signed record
  themselves and only ever move forward.
- **Phone and watch releases** go out on a stable and an experimental channel with a pinned signing certificate. The
  watch updater refuses builds for the wrong device class; the watch face is validated against Google's Watch Face
  Format validator.
- **Snapshots** before every privileged package run, and a firewall plus a hardening drop-in for the brain's service.

## Verifying what can't be unit tested

- Visual work is rendered from each surface's own code (desk overlay headless, apps on emulators) and checked by pixel
  sampling, never only by eye.
- Real-device-only behavior (wrist gestures, a real night of sleep recording, some keyboard paths) is listed as owed
  rather than claimed.

## Scale

About 810 commits on the server since early November 2026; the server package is on the order of 110,000 lines of
Python, and the phone, watch and face are about 77,000 lines of Kotlin (not counting the forked keyboard).

## On film

No reel covers tests, CI check runs or signed deploys yet. Every other page links its footage; see
[Reels](../reels.md).
