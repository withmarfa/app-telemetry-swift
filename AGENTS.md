# app-telemetry-swift

The Swift package `WithMarfaTelemetry`: a PostHog client for WithMarfa's own apps, such as Marfa Mini. Errors go out as PostHog `$exception` events, and a fixed set of log events as OTLP/HTTP JSON to PostHog's logs endpoint.

- **It is inert until an app configures it** (`Telemetry.shared.configure(_:)`) and turns `isEnabled` on. It has no token, no default destination and no third-party dependency. Its one dependency is the Marfa Swift package (`withmarfa/marfa-swift`).
- **It is not part of Marfa,** and Marfa's own code carries no vendor dependency.
- **It is not a standard that an app built on Marfa should follow,** and no text here says it is.

## What may leave the machine

This list is a promise. Nothing reaches a request's body but:

- a `StaticString`
- a number, such as a log record's time
- a Boolean
- the app's own configuration: its name, its version and the project token
- the operating system and chip
- a count of withheld exceptions or dropped log records
- a random identifier that is new each time the app starts and is linked to no person
- a server refusal code that `FixedErrorText.isCode` accepts

Rules that keep it:

- A change keeps every path to a body inside this list.
- `MarfaError.fixedText`, in marfa-swift, gives an error its fixed type and sentence. Neither may include a value the error carries.
- `Destination` refuses a host that is not `https` (or `http` on this machine) or that carries a user name or password, because the project token travels with each post. The session follows no redirect, for the same reason.
- A change to what the package sends also changes `PrivacyInfo.xcprivacy` and the README.

## Build and test

```sh
swift build --disable-keychain
swift test --disable-keychain      # add --filter <test> to run one
scripts/lint.sh                    # before every push
```

- Without `--disable-keychain`, SwiftPM reads github.com credentials from the login keychain and can raise a dialog.
- CI fails on a warning in this package's own sources or tests.
- Tests inject the transport (`Recorder`) and the clock (`TestClock`), and use no network beyond a loopback server. No test touches the keychain.
- Swift 6 language mode. Swift Testing, not XCTest.

## Working here

- American English in code, comments and commits. Scoped Conventional Commits (`feat(package):`, `fix(ci):`), lowercase, present tense, under 70 characters.
- Make worktrees in `.claude/worktrees/` (`git worktree add .claude/worktrees/<name> -b <branch> origin/main`). Once the work is merged, remove the worktree and its local branch (`git worktree remove`, then `git branch -D`, because git sees a squash-merged branch as unmerged), and run `git pull --ff-only` on `main`. If git refuses a removal, report it rather than forcing it.
- Work reaches `main` only through a pull request from a feature branch. Never push `main`.
- Open a pull request as a draft, which runs only the Linux lints. Marking it ready runs everything.
- The required checks are `Full CI` and `Pull request description`. On a draft the roll-up job is named `Draft CI`, so `Full CI` stays expected and blocks a merge. The description needs the organization template's sections: **Summary**, **Changes**, **Testing**, **Notes for reviewers** and **Checklist**.
- Merge with a squash, branch deleted, once the review the risk calls for is done and every required check has passed.
- CI holds every run that Dependabot starts, so its pull request cannot merge untested. To check one, run `gh pr ready --undo <number> && gh pr ready <number>`, or push a commit to its branch. A rerun stays held. Do not close and reopen it: Dependabot then drops the update.
- Workflows use standard GitHub-hosted runners only, and `xcode-27` is one.
- No personal details of any machine or person: no absolute paths, hostnames, account names or credentials.
- Removed means gone: no shims, aliases or compatibility paths.

## Versions

- A version is a tag on this repository, where SwiftPM reads it. Each is the previous plus 0.0.1, whatever the change. No one writes a version into a file.
- The session that finishes a logical set of merged work, unless its brief says not to, creates the next tag from `main` with `gh release create`. There is no release workflow.

## Writing

- Public prose (README, docs, issues, pull requests) follows the Google developer documentation style guide, in American English.
- A code comment stays only if it says what the code cannot: a constraint from outside, a non-obvious reason, a trap. Never what the code does, history, a ticket or a person. When in doubt, it goes.

## Code Review Rules

Report only a real problem: one that breaks the issue's acceptance criteria, a rule written in an instruction file (quote it) or correctness, and say how it fails: the input, state or step, and what goes wrong. If you cannot say how it fails, it is not a finding. Leave formatting, lint and anything CI catches to CI, and skip any convention that is not written down. Check the whole tree, not only the diff, and name each finding by the check it breaks.

- **Done.** The acceptance criteria are met, the change was run for real in the conditions it will meet and not only compiled, new behavior has a test that was seen failing first, and what the pull request claims is true. A test that asserts absence has a witness: the same path with the condition removed produces the thing.
- **True.** A comment, doc, instruction file, README statement or privacy manifest the change touches or leaves untrue is a finding, fixed in the same change. New prose follows the standard under Writing for its kind. A claim of completeness ("all callers updated") is checked by searching, not accepted.
- **Nothing reaches a body by another path.** Every value in a request is on the list under What may leave the machine, at every path that builds one, including one the change adds. Nothing is allowed because a name or field someone else controls says it is safe.
- **Nothing left behind.** Dead code, shims, old names and references to removed things.
- **Inert until configured.** With no configuration, or with `isEnabled` off, nothing is queued, nothing is sent and nothing already queued survives turning it back on.
- **Real conditions.** A real clock, slow or absent peers, a redirect, an untidy host or token, and the 500-record and 20-exception queue limits. One failed send stays contained and never takes down the app or the queue.
- **Tests stay local.** A test uses the injected transport and clock or a loopback server, and no test reads or writes the keychain.
- **Flaky tests.** An unexplained flaky test is a finding: reproduce it, or say exactly why it cannot recur.

Mark a finding blocking when it changes what is sent or when, or breaks a criterion or rule, and a quick fix when it is a name, a stale reference or a wrong count. Keep a problem that was there before the change apart from findings against it, and list it only if it is clearly wrong and would keep coming up.
