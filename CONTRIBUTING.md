# Contributing

This is how to work in this repo. The binding rules are in [AGENTS.md](AGENTS.md). Read that first.

## Run the checks

You need Docker, make, bash, grep and git. You do not need Swift: it runs inside Docker.

```sh
make check
```

`make check` runs these steps in order, and stops at the first failure:

1. **Core guard.** It first runs its own self-test, then checks that `Sources/SpeakboardCore` never mentions `FoundationNetworking` or any `URLSession` name. It follows symbolic links, because SwiftPM compiles a linked file into the core.
2. **Docker ready.** It first runs the self-test of its stale containerd pid check, which needs no daemon. It starts `dockerd` if it is not running, and pulls the Swift image if it is missing.
3. **Core dependency guard.** It first runs its own self-test, then checks that the `SpeakboardCore` target in `Package.swift` is a regular target, declares no dependencies and sets no `path`, `sources`, plugins or build settings of any kind (`swiftSettings`, `cSettings`, `cxxSettings`, `linkerSettings`: so no unsafe flags, defines or language mode), that the package sets no `swiftLanguageModes` and its tools version is 6.x (below 6.0 the core would build as Swift 5, and a later major version may default to a later mode than the imports guard reads), and that the `SpeakboardCore` product holds only that target. Those are ways to compile code into the core, or ship code beside it, from outside the folder the core guard reads, or to build the core in a language mode other than the Swift 6 the imports guard reads it in. It does not close every way: it reads only those keys of the package, the target and the product. It reads the package as SwiftPM sees it (`swift package dump-package`), inside Docker.
4. **Core imports guard.** It first runs its own self-test. Then it fails if any Swift file under `Sources/SpeakboardCore` contains conditional compilation (`#if`, `#elseif`, `#else`, `#endif`), naming the file and line. The compiler reports imports only in code it compiles, and which branches it compiles depends on the platform, the target and the build's defines (`swift build` adds `DEBUG` and `SWIFT_PACKAGE`), so the core has no branches at all. This step reads the text, so an `#if` in a comment or a string fails too, on purpose. Apple-only code goes under `Apple/`. Then it asks the compiler which modules each file imports (`swift-frontend -emit-imported-modules`, inside Docker) and fails, naming the file and the module, if any is not `Foundation`. Reading the compiler's answer rather than the text means every spelling of an import counts, and with no conditional compilation the compiler sees every import. It reads every file as Swift 6, which step 3 makes the only mode the core builds in. It fails closed: a failing `find`, a missing frontend, a non-zero exit (a syntax error, or a toolchain that drops the flag) or no output file fails it.
5. **Keyboard extension guard.** It first runs its own self-test. Then, for `Apple/Keyboard` and `Apple/KeyboardKit` (the code linked into the extension), it fails on any file that is not a Swift file (an `Info.plist` aside), on conditional compilation (for the core's reason: the compiler reports imports only in branches it compiles), and on any import of a module outside an allowlist: Foundation, UIKit, QuartzCore, OSLog, SpeakboardCore and KeyboardKit, each justified in `scripts/extension-guard.sh`. It reads the imports with the compiler (`swift-frontend -emit-imported-modules`, inside Docker), so every spelling counts. As a second net, not a proof, it fails on networking names in the text (`URLSession` and its relatives, Network and CFNetwork types, Foundation streams, `contentsOf:`, BSD socket calls). On macOS CI (rung 2) the guard also checks that `project.yml` builds the extension and KeyboardKit exactly as the extension guard expects (their whole target entries: sources, dependencies, settings, and no other key, such as a build tool plugin or a script phase), with only known project-wide settings, the core from this repo, no multi-platform target, and no `preGenCommand`, `postGenCommand` or scheme pre- or post-actions, and that the built extension's binaries load no SwiftUI and no networking framework (`otool -L`). What none of this sees: networking through APIs the allowlist already lets in. `URLSession` reached without a new import, `Data(contentsOf:)` with a URL, `Stream` and BSD sockets live in Foundation and libSystem, so they add no import and no linked library; only the text net might catch them. The manifesto's full privacy gate is its own ticket, KEY-11 ("Privacy gate: no networking code in the keyboard extension").
6. **Literal guard.** It runs its own self-test. The guard fails on a number typed into the keyboard's view code (`Apple/Keyboard` and `Apple/KeyboardKit`, every Swift file there, whatever its name) and on a colour made from literals, naming the file and line: every dimension and colour comes from the generated tokens (`KeyStyle`, `Palette`, `Typography`, `Metrics`). It asks the compiler rather than reading the text: the rules are judged on `swift-frontend -dump-parse` (inside Docker; it needs no UIKit), so comments never count and a number written inside a string's text is not a number, and the type-checked dump is used only to find each finding's line. A colour made from literals is any literal in the arguments of a `UIColor`, `CGColor` (or other colour type) initialiser or a Core Graphics colour function, a named colour (`UIColor.white`, `.clear`), `#colorLiteral`, or a hex colour string. It allows three literals outside colours, and no other: `0` (or `0.0`), `1` as the whole right-hand side of `+=` or `-=`, and `2` after `/`. It fails closed: a missing frontend, a file it cannot parse or a dump it does not know fails it. What it cannot see (constants from other modules, a typealias of a colour type, and the rest) is listed in `scripts/literal-guard.sh`. Then it checks the real folders.
7. **Screenshot self-tests.** The self-test of `scripts/screenshots-from-log.sh`, which recovers the keyboard's screenshots from a saved job log (KEY-68; see "Reading the screenshots" below), and of `scripts/captures-needed.sh`. The first builds logs with blocks printed by `scripts/screenshots-to-log.sh`. It checks that these give back the very bytes that went in: a clean block, one with the log's timestamps, CRLF line ends, two blocks in one log, the job-log tool's JSON (with braces and the key's name in its message), a failed-only fetch by run id that holds one job, and a group printed as the screenshots jobs print it. It checks that these fail, writing nothing: a truncated or altered block, a missing end marker, a log cut at its start, a duplicate name (or two that differ only in case), two JSON files run together, a block planted after the JSON, a failed-only fetch that holds two jobs or a second entry with no log, a log with no blocks, a SHA-256 that differs after the copy (faked; the out folder stays empty), a group over its line budget and a group with a screenshot missing. It checks that every byte it prints from a log, in its output and its failure messages (the JSON reader's included), is a newline or printable ASCII, 8-bit controls shown as `?`. For KEY-9 it prints and recovers a capture of Apple's keyboard in its own group, the descriptions `prepare` makes for every state and a band (with a run id and a commit), the manifest group and the groups as the matrix's JSON, and checks that a missing capture fails its group, that a failed check of a capture is recorded and its image still printed, with the failure above it, that a group name with a quote is refused and that `describe` refuses a character the block would refuse. The second checks, in a throwaway git repository, when a run takes the reference captures of Apple's keyboard: that its list is the one the test expects, and that a change under every entry takes them; a dispatch as its input says (a newline in the input adds no line); a renamed dependency, a renamed-away one, and names with a non-ASCII character or a double quote; a branch that changed a capture file since `main` in an earlier push; not a docs-only push or a branch equal to `main`; a push to `main` by its own range; and every case it cannot work out (no previous commit, a force push, no `origin/main`, an `origin/main` with no merge base with the branch, and `git diff` failing, from a `git` stub first on `PATH`, for the push's range and for the branch since `main`); and paths that differ from an entry only in letter case (`apple/app/…`, `Project.yml`), which the Mac's case-insensitive file system puts inside the entry, so the match ignores case. Both run in the Swift image, as the recovery does on Linux, and natively in `make check-native`.
8. **Design tokens.** It checks that the pinned token export in `DesignTokens/` has the SHA-256 that `DesignTokens/tokens.pin` records, then runs the generator and fails if `Sources/SpeakboardCore/Layout/GeneratedMetrics.swift` or `Sources/SpeakboardCore/Layout/GeneratedDrawingTokens.swift` differs from what it makes. See "Design tokens" below.
9. **Build.** `swift build`
10. **Tests.** `swift test`
11. **Format check.** `swift format lint --strict` on `Package.swift`, `Sources`, `Tests`, `scripts` and `Apple`. swift-format reads syntax only, so the Apple code is linted in the Linux image too, without UIKit.

It ends with `make check: OK`.

The Swift image is pinned to `swift:6.4.2-resolute` (Swift 6.4.2 on Ubuntu 26.04) in the `Makefile`. To change the Swift version, change `SWIFT_TAG` there, in its own commit.

The image is pinned by tag, not by digest. A tag can be re-pushed to point at a different image, and official images are rebuilt from time to time. On 15 Nov 2026, `swift:6.4.2-resolute` was the image with ID and digest `sha256:0384f00cf80f81064a907c249a0ad56a1648906f65075a95b1827e88de666e21`. Whether to pin by digest is the owner's call.

### In a fresh agent container

`make check` works in a fresh agent container with nothing set up. Expect two things on the first run:

* Nothing starts `dockerd`, so `make check` starts it in the background, as root. Its log is `/tmp/dockerd.log`.
* If `docker info` fails after the container's worker restarted, and `/tmp/dockerd.log` says "containerd is still running" for a process that no longer exists before `dockerd` exits, a stale `/var/run/docker/containerd/containerd.pid` is the cause. `make check` removes it, and the sockets beside it, before it starts `dockerd`, but only when no `dockerd` is running and the pid's process does not exist.
* The image is about 1.3 GB to download. Docker Hub rate-limits anonymous pulls, so `make check` pulls from `mirror.gcr.io/library/swift` first and from Docker Hub only if the mirror fails.

### On a Mac

`make check-native` runs the same steps as `make check` without Docker, with the active Swift toolchain:

```sh
make check-native
```

It needs Xcode, and Xcode's toolchain must be the active one. With only the Command Line Tools (their Swift is 6.3.3), the tests fail to compile with `no such module 'Testing'`. Check with `xcode-select -p`, which must print a path inside Xcode, and select Xcode with `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer` if it does not. The scripts are written for the bash 3.2 at `/bin/bash` and the BSD tools macOS ships, so nothing needs installing from Homebrew.

It first checks that every tool the steps use is there (`swift`, `swift format`, the compiler frontend, a SHA-256 tool, and the rest) and fails, naming the tool, if one is not: a missing tool is a failure, never a skip. On macOS it finds the compiler frontend for the core imports guard with `xcrun -f swift-frontend`, and fails if the Command Line Tools are selected. It also fails unless the active Swift is the version the Makefile pins in `SWIFT_TAG` (6.4.2 today; Xcode 27.2 has it), because several of the guards' facts were checked with that version. After an Xcode update that brings another Swift, either select a toolchain with the pinned version, or change `SWIFT_TAG` in its own commit, which moves `make check` and `make check-native` together. Then it runs steps 1 and 3 to 11 above, each guard with its self-test, and ends with `make check-native: OK`. Step 2 is not part of it: it looks after the Docker daemon on a Linux host. (Its self-test says it is skipped on a host with no `/proc`, such as macOS.)

On macOS, `swift test` skips the allocation tests, with a message: there is no heap-allocation counter for macOS (KEY-8 found none that is sound with public API). Expect every test to pass except those 3, which skip. They run only on Linux (`make check`, or `make check-native` there).

The step targets take `NATIVE=1` to run one step on the host too: `guard-deps`, `guard-imports`, `guard-extension`, `guard-literals`, `screenshots-selftest`, `metrics-check`, `metrics`, `build`, `test`, `format-check` and `format`, for example `make NATIVE=1 guard-imports` (`guard` always runs on the host). `make check` refuses `NATIVE=1`, whether it comes from the command line or the environment. The variables the steps read (`RUN`, `DOCKER_READY`, `SWIFT_TAG`, `CHECK_STEPS` and the rest) are declared `override`, and the repo is mounted by the shell's working directory, not make's `CURDIR`, so a value given for any of them on the command line, in the environment or through `MAKEFLAGS` is ignored. Make's own flags (`-i`, `-k`, `-o`, `-n`, `-t`), its own variables (`SHELL=`, `MAKE=`) and edits to the `Makefile` are not defended: with them, `make check: OK` can print for a check that did not run. CI, which runs the `Makefile` unmodified, is the authority for a green check. `make check-native` also works on Linux with Swift installed, but `make check` in Docker stays the check every ticket must pass.

### Other targets

| Target | What it does |
| -- | -- |
| `make check-native` | Every step but Docker ready, on the host, without Docker. See "On a Mac" |
| `make guard` | The core guard and its self-test only. Needs no Docker |
| `make guard-deps` | The core dependency guard and its self-test only |
| `make guard-imports` | The core imports guard and its self-test only |
| `make guard-extension` | The keyboard extension guard (sources) and its self-test only |
| `make guard-literals` | The literal guard and its self-test only |
| `make screenshots-selftest` | The screenshot recovery's self-test only |
| `make metrics-check` | The design token step only |
| `make metrics` | Regenerates the metrics tables and the drawing tokens from the pinned token export |
| `make build` | `swift build` in Docker |
| `make test` | `swift test` in Docker |
| `make format-check` | The format check only |
| `make format` | Rewrites Swift files in place to match `.swift-format` |
| `make clean` | Removes `.build` |

## The build loop

Each ticket goes through this loop.

1. The orchestrator moves the ticket to In Progress and starts a builder.
2. The builder reads the ticket, `AGENTS.md` and the manifesto. It builds the ticket and nothing else.
3. The builder runs `make check`, commits, pushes, and returns a summary and a testing report.
4. A fresh reviewer reviews the pushed commits against the ticket. It checks the evidence itself. Its verdict is **approve**, **approve with changes** or **rework**. Each finding is a **blocker**, **should-fix** or **nit**.
5. If the verdict is not approve, the builder fixes every blocker and should-fix, or disputes it in writing with a reason the next reviewer can check. It answers every nit. It pushes the fixes on top.
6. A new reviewer reviews the new head. The loop ends when a round approves with no blocker or should-fix open. After 5 rounds, the orchestrator stops and asks the owner.
7. The orchestrator records each round on the Linear ticket. It moves the ticket to Done once the approved commits are on the working branch and their checks pass. Approved work reaches `main` through the ticket's pull request, which the orchestrator merges once the ticket is approved (its reading of the owner's standing rule of 16 Nov 2026; see "Where work lands" below).

A fresh fixer replaces the builder when the same finding survives two rounds, when the findings say the approach is wrong, or when the builder's context has degraded. The orchestrator asks the owner before round 5 if a dispute survives a second reviewer, or if round 3 repeats round 2's findings.

## Where work lands

There are two branches (ADR-0021, which replaced the one-branch rule of ADR-0013 on 16 Nov 2026):

* `feature/sharp-einstein-aydugs` is the working branch. Every ticket is built on it and pushed to it, one repo-changing ticket at a time, and reviewed there. Reviews are recorded on the Linear ticket.
* `main` holds work a fresh reviewer has approved. It reaches `main` through a pull request from the working branch. The owner's standing rule of 16 Nov 2026 is "merge PRs when done instead of large PRs" (recorded on ADR-0021). The orchestrator reads it so: one pull request per ticket, which may also hold a small follow-up ticket built and reviewed with it, opened by the orchestrator and merged by it once a fresh reviewer has approved the ticket. After a merge, the working branch continues from `main`. `main` is never red: nothing is merged unless the checks passed on the commit being merged.

A builder pushes only to the working branch. It never pushes to `main`, never creates a branch, and never opens or merges a pull request.

Push your commits, so that nothing is lost if the container is reclaimed. The reviewer reviews a named commit. If a ticket is rejected and cannot be rescued, the orchestrator reverts its commits.

## Commit messages

```
[KEY-n] Subject in the imperative, under about 70 characters

A short body that says why the change was made, not only what it does.
```

`KEY-n` is the ticket's Linear ID. Every commit of a ticket carries it, so the ticket is one commit range. Add any attribution lines your session asks for at the end.

## The four rungs

Every testing report names the rung that verified the work.

| Rung | Where | What it can prove | Status today |
| -- | -- | -- | -- |
| 1. Linux Swift | The agent's container, Swift in Docker | The core: build, unit tests, formatting | Working. This is `make check` |
| 2. macOS CI | GitHub Actions macOS runners | The Xcode project builds, simulator tests, screenshots | Working (KEY-8): `.github/workflows/macos.yml` on the `xcode-27` runner, Xcode 27.2, on every push. See "macOS CI" below |
| 3. The owner's Mac | Remote Control from the Claude desktop app | Interactive Xcode, the simulator, Instruments | Working: Xcode 27.2 and the iOS 27.2 simulator. `make check-native` runs the core's checks there (KEY-57), and the Xcode project builds and runs there as on macOS CI (KEY-8). The 3 heap-allocation tests skip on macOS: there is no macOS allocation counter, so they run only on Linux (`make check`, or `make check-native` there) |
| 4. A real iPhone | TestFlight | Latency, memory, battery, haptics, the app hop, the microphone. The only rung that proves a budget | No developer account or test iPhone yet |

Rung 1 also runs on GitHub. Every push to the working branch or to `main` runs `make check` on a GitHub-hosted Linux runner (`.github/workflows/linux.yml`), and each run uploads its log as the artifact `make-check-log`. Still run `make check` yourself before you push.

### macOS CI

Every push to the working branch or to `main` also runs `.github/workflows/macos.yml` on GitHub's `xcode-27` runner. It selects Xcode 27.2, whose Swift is the pinned 6.4.2 (the runner's default is 27.1), prints what the runner has (Xcode installs and their Swift, SDKs, simulator runtimes and devices), and then:

1. `make check-native`.
2. Installs XcodeGen from its release zip, checked against a pinned SHA-256, and generates the project. It fails if generating leaves any file git would see.
3. Builds the app and the keyboard extension for the iPhone 18 Pro simulator, iOS 27.2.
4. The extension guard's macOS-only checks: its `project` self-test, `scripts/extension-guard.sh project project.yml` (the project builds the extension and KeyboardKit exactly as the extension guard expects (their whole target entries: sources, dependencies, settings, and no other key, such as a build tool plugin or a script phase), with only known project-wide settings, the core from this repo, no multi-platform target, and no `preGenCommand`, `postGenCommand` or scheme pre- or post-actions) and `scripts/extension-guard.sh binary` on the built extension (no SwiftUI and no networking framework loaded).
5. The unit tests (`KeyboardKitTests`).
6. `scripts/sim-keyboard.sh`: when the run takes them, the reference captures of Apple's keyboard (below) on a simulator of their own; then a fresh simulator, its hardware keyboard set to disconnected, a screenshot of the keyboard's view in the app's harness, then the keyboard extension enabled with Full Access and shown in the app's text field, with screenshots in light and dark appearance. It fails unless the extension itself logs that it ran with Full Access and a layout with keys (`keys=` in its log line is the layout's key count: it does not show that anything was drawn). How it enables the keyboard is in the script. Then, on the same simulator, the UI tests (`Apple/SpeakboardUITests`, scheme `SpeakboardUITests`) type through the keyboard extension, in light and in dark appearance. They find Speakboard's view by its accessibility identifier (or fail), tap key centres computed from the core's layout and read the app's field back: "hi", a double space as a double tap on the space bar, "ok" and a delete must give "Hi. O", and after a double tap on Shift, "ab" must type "AB", so the caps lock screenshot is known to show caps lock. Then, after two deletes and a tap on Shift to turn it off, a tap in the gap between the "g" row and the row below it and a tap in the margin left of "a" must type "g" and "a" (KEY-24: every point of the keys' touch area, the view below the suggestion strip out to one row gap beyond the outermost keys, belongs to its nearest key), so the field reads "Hi. Oga". The test checks with the core that each of those two points is on no key by the exact hit-test. The screenshots of Shift automatic, off, on and in caps lock are in the result bundles, and so is one of Apple's keyboard when the test finds it up before it switches to Speakboard (it often does; the test adds nothing that brings it up).
7. `scripts/screenshots-to-log.sh prepare`: crops and scales the screenshots for the screenshots jobs (KEY-68), and uploads them as the artifact `screenshots-for-logs`. Then Linux jobs of the same workflow, one per group in the prepare step's `groups.txt`, fetch that artifact and print a group each into their own job logs. See "Reading the screenshots" below.

**Reference captures of Apple's keyboard (KEY-9).** On a simulator where Speakboard is never enabled, so the keyboard on screen can only be Apple's, `sim-keyboard.sh` runs the UI test `AppleKeyboardCapturesUITests` alone, in light and then dark appearance. The app shows only its field, at the top of a plain screen (`-SpeakboardPlainField`), so nothing but the system background shows through the keyboard's translucent panel; the field takes the default keyboard type. The test takes Apple's keyboard through five states and proves each one before its capture: letters upper case (automatic Shift in the empty field: "a" types "A", then deleted), letters lower case (after "A", "b" types "Ab": Shift is off mid-word), caps lock (a double tap on Shift: "cd" types "CD", and after they are deleted it is still caps lock; a synthesised double tap can land as two single taps, so it is tried up to six times within 240 seconds, each try after two single taps on Shift that the keyboard answers quickly, leading with `tap(withNumberOfTaps: 2)` on the Shift button and alternating with a `doubleTap()` on its coordinate, and the log says which gesture gave caps lock), the numbers plane ("123": digit keys and no letter keys) and the symbols plane (no digit or letter keys, and keys other than the numbers'). Each marker says what the field holds. The test launches the app with up to 3 tries, each waiting for it to run in the foreground with its field, and logs each as a `launch try N` line; a `launch()` that itself fails records a failure the test cannot catch, so `sim-keyboard.sh` runs such a pass once more when its log shows the launch error and no capture was taken (a `sim-keyboard: launch try 2` line says so), and the measurements' pass the same way (KEY-70). A pass that still fails fails the step. Before the first capture it waits up to 10 seconds for the suggestion bar's candidates to show in the accessibility tree, and never fails on it (the log says whether the tree showed them); it dismisses iOS's first-run slide-to-type card if it is up (it once covered a capture; the script also sets a preference meant to stop it, whose name is not documented) and proves the keyboard takes taps. It finds the keys by their accessibility labels and identifiers and logs the keyboard's accessibility tree, a line at a time, as `speakboard-ui:` lines. It fails unless Apple's on-screen keyboard is up, with its keys, wholly inside the crop and not covered by that card: with a hardware keyboard connected, iOS shows none. The script sets the Simulator app's Connect Hardware Keyboard setting to off and prints what it reads back; that setting acts only when the Simulator app runs, which the script also prints, so the on-screen check is the one that counts. They run on a fresh simulator of their own, where Speakboard is never enabled, deleted before the typing proof's simulator is made: on the typing proof's own simulator, Apple's keyboard in use rewrote the simulator's current keyboard setting, and Speakboard did not come up. If the captures fail, the typing proof still runs, and the step fails at its end, with a short summary of the UI test logs as its last lines. The 10 captures, each the bottom two fifths of the screen at full resolution, lossless PNG, are evidence about the simulator, not a device. They live only in the run: its artifacts and its job logs, never in the repository. Just before each screenshot the test reads the keyboard's tree again and fails unless it shows the state: letter keys in the right case, Shift's value `Caps lock on` for caps lock and none otherwise, and the planes' digit and letter checks. `prepare` fails unless each capture's top 10 crop rows are one colour (so the panel's top edge is inside the crop), and unless, within one appearance, the background above the panel and the strip below the keys are the same in all five captures; each run first shows both checks able to fail.

**When a run takes them.** The captures cost about 10 minutes, so a run takes them only when it is asked to or when what they depend on changed (`scripts/captures-needed.sh`): a run started by hand (Actions, `macos`, Run workflow) with its `captures` input true, the default; or a push that changes anything under `Apple/SpeakboardUITests/` or `Apple/App/`, `scripts/sim-keyboard.sh`, `scripts/screenshots-to-log.sh`, `scripts/screenshot-image.swift`, `scripts/captures-needed.sh`, `.github/workflows/macos.yml` or `project.yml` (`scripts/captures-needed.sh --list`). On a branch other than `main`, a push also takes them when the branch has changed one of those since `main` (since its merge base with `origin/main`): so every push of a pull request that touches them takes the captures, and the head that is merged has run them. The merge of such a pull request to `main` takes them again, because the merge's own range changes those files. When it cannot tell (a new branch, a force push, no `origin/main`), it takes them. The `apple` job's log says in one line whether the run takes them and why; a run without them has no `apple-…` and no `manifest` jobs, and the typing proof and its screenshots are unchanged. The simulator step has its own 90-minute limit, within the job's 115; the workflow's comment gives the worst case it is set from.

**Citing a capture.** A `measured` design token cites the run id, the capture's name and its SHA-256: the same name can hold other bytes in another run. Each marker and manifest line carries the run id and the commit. A band's `rows=` in the manifest gives its rows on the screen, so a band can be measured on its own. The evidence does not last: the artifacts are kept 30 days (the workflow's `retention-days`), and the job logs as long as the repository's log retention setting keeps them. So whoever measures tokens from a run's captures keeps a copy of the files they measured from, with the manifest, and records on their ticket where it is. Publishing a copy inside the design system is the owner's decision. The first capture of a run (light, letters upper case) is sometimes taken before the suggestions arrive, so its suggestion bar may be empty: measure the bar from another capture.

**Measurements of Apple's keyboard (KEY-71).** In a run that takes the captures, after all ten of them, on the same simulator, in light appearance, `sim-keyboard.sh` runs the UI test `AppleKeyboardMeasurementsUITests` alone. It taps points near the keys' edges and reads what each tap did: under the space bar, 1 pt at a time from 1 pt to 7 pt past the keyboard frame's bottom (did it type a space?), and under the 123 key inside the frame (did the plane change?); in the gap between a second-row letter and the third-row letter under it, and between a third-row letter and the space bar, 1 pt at a time (which letter, if any?); and in the margins left of "a" and right of "l", 2 pt at a time. It then types every key of the three upper rows of the numbers and symbols planes in an empty field, and logs the string each typed with its code points and the plane after it (the double quote and the apostrophe after a letter too), and the plane after a digit and a space and after an apostrophe. Key frames come from the accessibility tree, whose frames tile the keyboard, so the edges of each key's visible face are read from a screenshot (logged with the frame they came from). Each tap waits up to 3 seconds for the field or the plane to change, else it counts as nothing; the field holds one letter before each tap (what a tap on "a" gives in the empty field, "A" or "a": automatic capitals decide which, so it is compared without case), and a typed space is deleted before the next, so the double-space full stop never happens. Every result is a `speakboard-measure` line, with a `summary` line for each measurement; the simulator step prints them all as a block at its end, and the `apple` job's last step prints them again, so a short tail of the `apple` job's log holds them. They are data, not pass or fail: the test fails only when a measurement cannot go on (the keyboard is not up, the plane or the field is not what it should be), and then the step fails at its end, after everything else has run. This is simulator evidence: a synthesised tap is a point, with no contact area and no finger, so it shows where iOS sends a tap at a point, not where a finger's touch lands.

It uploads the screenshots and logs, without the UI tests' result bundles, as the artifact `macos-screenshots-and-logs`. To run the same on a Mac:

```sh
xcodegen generate
xcodebuild -project Speakboard.xcodeproj -scheme Speakboard \
  -destination 'platform=iOS Simulator,name=iPhone 18 Pro,OS=27.2' -derivedDataPath .build/xcode test
scripts/sim-keyboard.sh .build/xcode/Build/Products/Debug-iphonesimulator/Speakboard.app \
  "iPhone 18 Pro" com.apple.CoreSimulator.SimRuntime.iOS-27-2 .build/screenshots .build/xcode
```

The bundle identifiers in `project.yml` are placeholders until the owner has an Apple Developer account. Simulator builds need no signing, and no team is set.

To read a run, read its job log with the GitHub job-log tool (`get_job_logs`). To find the job, list the branch's runs and match the head SHA, then list that run's jobs; for a red run, the job-log tool takes the run id with its failed-only option. The log holds the full `make check` output. You can list a run's artifacts, but you cannot download their contents from a session until the owner resolves KEY-54. Do not try, and do not ask the owner for a network change for it.

### Reading the screenshots

The artifacts cannot be downloaded (KEY-54), so the screenshots travel as text in job logs (KEY-68). GitHub's job-log tool returns at most the last 5,000 lines of a job's log, whatever `tail_lines` asks for, so each group is printed by its own small job. That 5,000 is the one hard limit. Each job prints at most its budget of 4,600 lines of images, and fails, printing nothing, if they would take more; with the job's own lines (211 on a475ff9) its whole log stays under 5,000. The `apple` job, which builds, tests and types, prints none and keeps its own log short. The macOS workflow's jobs:

| Job | Images |
| -- | -- |
| `screenshots (keyboard-light)` | `keyboard-light.png`: the keyboard extension in the app's field, light; the keyboard region (the bottom two fifths of the screen) at full resolution, lossless PNG |
| `screenshots (keyboard-dark)` | `keyboard-dark.png`: the same, dark, taken after switching to dark with the keyboard up |
| `screenshots (ui-light)` | `shift-auto-light.jpg`, `shift-off-light.jpg`, `shift-on-light.jpg`, `caps-lock-light.jpg`: the UI test's screenshots, the same region at half size, JPEG; and `apple-keyboard-light.jpg`, Apple's keyboard when the test found it up before it switched to Speakboard (a `speakboard-screenshot none` line says when it did not) |
| `screenshots (ui-dark)` | the same five, dark |
| `screenshots (apple-<state>-<appearance>)` | Only in a run that takes the captures (see above). `apple-<state>-<appearance>.png`, one per job, ten jobs: a reference capture of Apple's keyboard (KEY-9), state `letters-upper`, `letters-lower`, `caps-lock`, `numbers` or `symbols`, appearance `light` or `dark`; the same region at full resolution, lossless PNG. A capture too big for one job's budget is cut into the fewest bands of rows that each fit, `-1-of-3.png`, `-2-of-3.png` and so on, top to bottom, each printed by its own job (`screenshots (apple-<state>-<appearance>-1-of-3)` and so on): the bands, stacked in order, are one image, and each band's `rows=` in the manifest says which screen rows it holds |
| `screenshots (manifest)` | Only in a run that takes the captures. No image: the manifest, a `speakboard-capture` line per capture of Apple's keyboard with its name, state, appearance, iOS version, model, pixel size, crop rows, screen size, scale, keyboard frame, what the field holds and what is behind the keyboard, byte count, SHA-256, the group that prints it, the run id, the commit and the device. Its log is short and comes back whole from the job-log tool. The `apple` job's log prints it too |

Each image is a block between `speakboard-screenshot begin` and `end` lines, with its name, byte count, SHA-256 and what it is. To look at them:

1. List the branch's runs of the `macos` workflow, match the head SHA, and list that run's jobs. Pick the `screenshots (...)` job with the images you want. For the reference captures of Apple's keyboard, the head's run may have none (its `apple` job's `speakboard-captures:` line says why): take the newest **green** run of the branch that has a `screenshots (manifest)` job (a red run can have one too, with captures whose checks failed), or start one by hand (Actions, `macos`, Run workflow, on the branch, with `captures` ticked; or `gh workflow run macos.yml --ref <branch> -f captures=true`). A `measured` token cites that run's id.
2. Call the job-log tool with that job's `job_id`, `return_content` true and `tail_lines` 5000. For `screenshots (manifest)`, whose log is short, the answer comes back inline: read its `speakboard-capture` lines there, and stop. For an image job the answer is too long to show, so the tool saves it to a file and its message names the file. That file is the tool's JSON; the recovery script reads it as it is, or a plain log. A failed-only fetch by run id works too when it holds one job; when it holds several, the script refuses it and says to fetch one job by its `job_id`. The file may be in a folder (under `/root/.claude`) that your session needs a permission to read or copy; if you cannot read it, stop and ask whoever runs you to copy it into your scratch folder.
3. `scripts/screenshots-from-log.sh <that file> <a new folder>`. It writes each image whose byte count and SHA-256 match what was printed, and fails, writing nothing, on a cut or altered block. Each job's log works on its own.
4. Open the images with the Read tool.

When a screenshots job fails, the workflow run fails too, but the `apple` job keeps its own result: it is the one that says whether the build, the unit tests and the typing proof passed. The screenshots jobs run only when the `apple` job uploaded the prepared images, which it does when at least one image was made, whether it then passed or failed (the simulator step failing on its own 90-minute limit included), and not in a cancelled run. What happens when the whole job times out is not shown. Only groups whose images were all made get a job, so an `apple` job that fails part way gives its own failure and the images that exist; an `apple` job that fails before any image is made is the run's only failure, and if the upload ever gives no artifact id, the `apple` job fails rather than the screenshots being skipped silently.

## Where code goes

```
Package.swift
Sources/SpeakboardCore/    the core: pure Swift, Foundation only, builds on Linux
  KeyboardLocale.swift     the locale type, shared by every area with data per locale
  Layout/                  key layouts, per-device metrics, hit-test geometry, and the keys'
                           colours, fonts and shadow (the drawing tokens and KeyStyle)
  Typing/                  the key-event state machine, and which events the fingers on the
                           keyboard make (KeyTouches: hit targets and rollover)
  Autocorrect/             touch model, lexicon, language model, suggestions
  Cleanup/                 transcript rules
  Session/                 the dictation session state machine and message schema
  Budgets/                 the manifesto's budgets as data, read by tests
Tests/SpeakboardCoreTests/ tests for the core
Tests/AllocationCounter/   test support: counts heap allocations (C, Linux), for tests only
DesignTokens/              the pinned design token export the metrics tables come from
scripts/                   the scripts behind make check, and the metrics generator
Makefile                   make check
.github/workflows/         CI: linux.yml runs make check, macos.yml the Xcode build, tests,
                           screenshots and the typing proof, on every push
Apple/Keyboard/            the keyboard extension: UIKit and Core Animation only, no SwiftUI
Apple/KeyboardKit/         linked into the extension (and the app's harness): the keyboard
                           view and its typing adapter, and the only app or extension code
                           that imports the core (the test targets import it too)
Apple/KeyboardKitTests/    unit tests for KeyboardKit, run in the simulator
Apple/SpeakboardUITests/   UI tests that type through the keyboard extension, run by
                           scripts/sim-keyboard.sh
Apple/App/                 the containing app: SwiftUI
project.yml                XcodeGen definition of the targets; the .xcodeproj is never committed
```

These come later, with their own tickets:

```
Apple/KeyboardKit/         also: key popups, haptics, IPC client
Apple/AppServices/         linked into the app only: audio, speech engines, storage,
                           anything that may touch the network
Evals/                     typing and dictation evaluation sets
```

Put logic in the core whenever you can. It is the fastest place to build and test.

Each file name must be unique within the core, even across folders. Swift requires it.

## Design tokens

Key geometry and the keys' colours, weights and typeface come from one source: the design system's token export in Claude Design. A copy is pinned in `DesignTokens/`, beside the schema, validator and format note published with it. `DesignTokens/tokens.pin` records the design system's URL, the publish label, the token set version and each file's SHA-256.

`scripts/generate-metrics.swift` makes two files from the pinned export, each naming the export's token set version and SHA-256 in its header:

* the core's metrics tables, `Sources/SpeakboardCore/Layout/GeneratedMetrics.swift`: one row per device class and orientation, one column per token that varies by both, each cell with its value, tolerance, kind and placeholder flag;
* the drawing tokens, `Sources/SpeakboardCore/Layout/GeneratedDrawingTokens.swift` (KEY-62): `Palette`, one row per appearance (light, dark) with one column per colour token, and `Typography`, the label weights and the typeface, each with its tolerance, kind and placeholder flag. They are plain values (no UIKit types); `KeyStyle` reads them, with the metrics, to say what each key looks like.

It copies every value as the export gives it. Never edit the generated files or the pinned export by hand: `make check` fails on both.

To move to a new export:

1. Fetch the new `speakboard-tokens.json`, its schema, `validate-tokens.py` and `export-format.md` from the design system, at a named publish label.
2. Validate it with the schema published beside it: `python3 -I DesignTokens/validate-tokens.py DesignTokens/speakboard-tokens.json --schema DesignTokens/speakboard-tokens.schema.json --expect-sha256 <hash>` (add `--no-measured` while no value is measured). It needs Python 3, which the Swift image does not have, so run it on the host.
3. Update every line of `DesignTokens/tokens.pin`.
4. Run `make metrics`, then `make check`, and commit the export, the pin and the generated files together.

## Formatting

The formatter is `swift-format`, which ships with Swift. Its settings are in `.swift-format`: 4-space indents, lines up to 120 characters, sorted imports, documentation on every public declaration, and no force unwraps or force `try` outside tests. swift-format does not apply those last two rules to test files.

Run `make format` to fix formatting. Then run `make check`.

## Testing report

Every builder returns a testing report in this form.

```
## Testing report: KEY-n

Commits: <first SHA>..<last SHA>
Rung: <1, 2, 3 or 4>, and what ran there

### Evidence
- `make check` on <commit>, from a clean state (no .build):
  <the tail of the output, ending with "make check: OK">
- <any other evidence: test output, screenshots>

### How each acceptance item was checked
- <item>: <how, and where the evidence is>

### Not checked
- <what was not checked, and why>

### Decisions not in the ticket
- <one line each>
```

## Definition of done

A ticket is done when all of these hold:

* Every acceptance item on the ticket is met, with evidence in the testing report.
* `make check` passes on the pushed head, from a clean state.
* The testing report names the rung, and says plainly what was not checked.
* A fresh reviewer approved the pushed commits, with no blocker or should-fix open.
* Every decision the ticket did not dictate is listed in the testing report.
* The orchestrator has recorded the review rounds and moved the ticket to Done.
