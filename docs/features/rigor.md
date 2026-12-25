# Engineering rigor and releases

## Tests

- **Server: 18,874 automated tests passing** (67 skipped) in a check run posted on a pull request on 2026-12-24, across
  487 test modules. The next run had 18,898 passing and one failure, in a test that depends on timing under load.
- **Apps:** about 2,060 test functions, unit and screenshot, across 242 test files (counted 2026-12-24), plus Android
  lint. The suites run once per theme, and each new theme had to leave the older ones' screenshots pixel-identical.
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

Measured on 2026-12-24: 1,025 commits on the server since early November 2026 and 555 on the apps since mid-November,
merges included; about 145,000 lines of Python in the server package; and about 93,000 lines of Kotlin in the phone and
watch apps, tests included, not counting the forked keyboard.

## On film

No reel covers tests, CI check runs or signed deploys yet. Every other page links its footage; see
[Reels](../reels.md).
