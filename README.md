# ios-release-workflows

One publish path for every iOS app in this account: archive with automatic
signing, export an App Store Connect IPA, upload it to TestFlight. The workflow
is reusable, so a repository adds a ten-line caller and gets the same behaviour
as every other app.

There is no secret in this repository, and nothing in it names an app: the key
arrives at run time as repository secrets, and every app-specific value is a
caller input.

## What a caller adds

`.github/workflows/publish.yml` in the app repository:

```yaml
name: publish

on:
  pull_request:
  push:
    tags: ['v*']
  workflow_dispatch:

jobs:
  testflight:
    # A pull request runs the tests and nothing else. Publishing stays gated on
    # TESTFLIGHT_ENABLED: dormant repositories still show a PR test run, and no
    # PR can start an upload.
    if: ${{ github.event_name == 'pull_request' || vars.TESTFLIGHT_ENABLED == 'true' }}
    # `@v1` is a tag that moves: it always names the newest v1.x released here,
    # and this repository moves it on every release. Actions resolves a branch,
    # a tag or a sha — never a glob — so a floating major tag is the only way to
    # take a fix without editing every caller. A repository that must not change
    # under it pins an exact tag instead (`@v1.0.1`).
    uses: mpvii/ios-release-workflows/.github/workflows/testflight.yml@v1
    with:
      scheme: <scheme>
      bundle-id: <bundle-id>
      project: <project>.xcodeproj
      xcodegen: true           # true when project.yml is the source of truth
      runner: macos-26         # pin the image that carries your Xcode
      xcode-version: "26.2"
      marketing-version-from-tag: true
      # beta-group: Personal   # default: the app's only internal group
      # assign-to-testflight: false   # only if testers are managed by hand
      # tests: false           # only for a repo with no test target yet
    secrets: inherit
```

**Trigger on the tag, not on the merge.** Each repository also runs
`mpvii/release` on merge to its default branch, which decides the version and
creates the tag. Publishing on the merge would race that tag creation — the run
sees no tag, or the previous one. Publishing on `v*` gives exactly one build per
release, already carrying its version. Do not add a merge trigger as well: the
same commit would publish twice.

`secrets: inherit` passes the repository secrets below. The App Store Connect
key is required; the signing certificate pair is optional (see "Signing: two
shared certificates"). No secret ever appears in the caller.

## Repository settings (once per app)

Three **Actions secrets**, copied from the key held outside the repository
(mode 600):

| Secret | Value |
| --- | --- |
| `ASC_KEY_ID` | the App Store Connect API key ID |
| `ASC_ISSUER_ID` | the issuer ID |
| `ASC_PRIVATE_KEY` | the `.p8` file's contents, verbatim (including the BEGIN/END lines) |
| `SIGNING_CERT_P12` | *(optional)* base64 of the shared Apple **Distribution** `.p12`, one line |
| `SIGNING_DEV_CERT_P12` | *(optional)* base64 of the shared Apple **Development** `.p12`, one line |
| `SIGNING_CERT_PASSWORD` | *(optional)* the `.p12` export password (shared by both) |

And one **Actions variable**:

| Variable | Value |
| --- | --- |
| `TESTFLIGHT_ENABLED` | `true` to let the publish run; leave unset and the job is skipped |

The key is team-wide: one key serves every app. Do not mint one per repository.
It has exactly two homes — the machine's copy, which is the original, and each
repository's Actions secrets. There is no third copy.

The signing certificates are the same shape but for signing, not upload: one
Apple Development identity and one Apple Distribution identity, shared by every
app (see below).

Set the secrets in the GitHub UI or with `gh secret set`; never commit them, and
never paste them into a ticket, a log or a PR.

## Tests on pull requests

The workflow has two jobs and the caller's event chooses one:

- `pull_request` runs **`test`** — `xcodebuild test` against the same `scheme`,
  `project`, `runner`, `xcode-version` and `working-directory` inputs that
  `publish` archives, so the tests and the shipped build cannot disagree about
  what "the project" is. It picks whichever iPhone simulator the image actually
  has, needs no App Store Connect key, and never archives or uploads.
- A `v*` tag push or a `workflow_dispatch` runs **`publish`** only. A tag is
  never gated on a simulator runner.

A caller adds `pull_request:` to its `on:` and widens the job's `if` as shown
above; nothing else changes. `tests: false` exists only for a repository with no
test target yet — it skips the job rather than reddening every PR. Every other
repository should leave it at the default `true`; a red test is information, and
turning it off hides it.

### The gate is read, not enforced

These repositories are private on GitHub's **free plan**, where branch
protection is unavailable. A red test check therefore **cannot block a merge**
mechanically. What it can do is put the result on the PR for Colonel to read:
the crew must not merge past a red check, and a green `plan` alone is not
evidence the code builds. Treating this as an enforced gate would be a lie; it
is an honour system with a visible signal.

## What the workflow does

1. On a pull request, runs `xcodebuild test` against the publish job's scheme and
   runner (above). Nothing else runs on a PR.
2. On a tag or dispatch, requires all three secrets and fails loudly if one is
   missing.
3. Writes the key to `$RUNNER_TEMP/appstoreconnect` (outside the checkout, mode
   600) and removes it in an `always()` step.
4. If the signing secrets are set, imports the shared signing identities into a
   private keychain so automatic signing reuses them instead of minting new
   certificates (see "Signing: two shared certificates").
5. Optionally runs `xcodegen generate` when `project.yml` is the source of truth.
6. `xcodebuild archive` for `generic/platform=iOS`, automatic signing, with the
   key for provisioning: `-allowProvisioningUpdates -authenticationKeyPath …`.
   `CURRENT_PROJECT_VERSION` is the commit count (see below); `MARKETING_VERSION`
   is the project's value unless `marketing-version` is passed.
7. `xcodebuild -exportArchive` to an App Store Connect IPA.
8. `xcrun altool --upload-app` with the key — nothing is printed but altool's
   own output, which never includes the key.
9. Waits for that upload to appear in App Store Connect, reports its
   **processing state** while it changes, and gets the valid build in front of
   its testers — added to an external group, verified in an internal one, which
   App Store Connect will not let anyone assign (see "TestFlight groups"). The
   run summary records the build, its version, the state, the group and how the
   build arrived.

The job timeout is 60 minutes because of step 9: processing is Apple's clock,
and a job that dies mid-wait leaves an uploaded build in no group — the exact
state the step exists to end.

## Marketing versions

The default is the project's own `MARKETING_VERSION`, as written in
`project.yml`. An app that treats the release tag as the version passes
`marketing-version-from-tag: true`, and the workflow takes the number from the
newest `v*` tag reachable from `HEAD`. With no such tag it fails rather than
quietly publishing the project's literal; the fix is to tag, not to guess.

Sequencing: the release action on the default branch cuts the tag and dispatches
this publish for it, so the tag exists before the upload starts. A hand-pushed
`v*` tag does the same thing. Dispatch by hand from the default branch only —
dispatching from a feature branch counts that branch's commits and burns build
numbers.

An app may also pass `marketing-version` explicitly, which wins over both. Pick
one source per app and keep it there; two sources is how a tag and a bundle drift
apart.

Never tag the same commit twice: if a release is wrong, fix forward with a new
commit and a new tag. `git describe` has to pick one tag when several sit on a
commit, so a re-tag makes the same code publish under whichever version it
happens to choose. The workflow counts the `v*` tags on the chosen commit and
fails when there is more than one, so this is caught in CI rather than in the
App Store history.

## Build numbers

TestFlight refuses a build number that is not higher than the last accepted one,
so the number has to be monotonic across every publisher of an app. This workflow
uses the commit count — `git rev-list --count HEAD`, with a full-history checkout
— which is what any local tool counting commits will also produce. CI and a local
upload therefore advance the same counter instead of racing two different ones.

An app may pass `build-number` to override it, but only if it does so
consistently wherever it publishes. Never let one publisher use the commit count
and another use a run number: whichever goes second is refused.

The practical rule for each app: one publisher. A local upload until CI is live,
CI after that, and no local uploads once CI is live. Since both paths use the
same counter and the same tag lookup this is not a hard constraint — two
publishers would agree — but one publisher is simpler to reason about than two
that happen to agree.

## TestFlight groups

`altool` uploads the build; it does not make it visible. A build that belongs to
no group sits in App Store Connect where no tester can see it, and Apple only
takes a build into a group once it has finished processing. So after the upload
the workflow looks the build up (by app, build number and the
`CFBundleShortVersionString` the archive carries), prints the processing state
as it moves from `PROCESSING` to `VALID`, and then makes sure the build is
actually in front of someone.

**An internal group cannot be assigned to.** App Store Connect answers
`POST /v1/betaGroups/{id}/relationships/builds` with 422 — "Builds cannot be
assigned to this internal group" — because it puts every valid build in the
group itself (the `hasAccessToAllBuilds` switch, which is what internal testing
is). So for an internal group the workflow does not write: it waits for the
build to appear in the group and fails if it never does, which is the only state
that is actually broken. For an external group it adds the build and verifies
the relationship afterwards. The run summary says which happened (`Distribution`).

**Which group.** The app's **internal** group by default — those are the people
who can install a build the moment it is valid. Resolution is deliberately
strict, because guessing is how a release reaches the wrong audience:

| The app has | The build goes to |
| --- | --- |
| exactly one internal group | that group |
| several internal groups | **fails**, listing them: pass `beta-group: <name>` |
| no internal group | **fails**, listing the groups: create one, or pass `beta-group` |

A caller names a destination explicitly with `beta-group: Extras` — external
groups work the same way, they only need naming because they are not the default.
A repository whose testers are managed by hand entirely passes
`assign-to-testflight: false` and keeps the old behaviour.

**The quiet failure is a group with nobody in it.** An assignment to an empty
group is technically done and reaches no one, so the workflow reads the group's
testers and warns when there are none. The state the release should leave is "in
the group", so it does that anyway and says what is missing.

**And a build can be valid, in the group, and still uninstallable.** TestFlight
also waits for Apple's encryption question, which is a separate gate from
processing. The `ITSAppUsesNonExemptEncryption` Info.plist key answers it at
upload, so an app that declares it never sees the prompt; the workflow reads the
build's `usesNonExemptEncryption` and warns, marking the run summary
`not answered`, when the answer is missing. It still assigns the build — "in the
group" is the right end state — but the warning is the difference between
"shipped" and "shipped, and nobody can install it yet".

**When it fails, it says what survives.** The build *is* uploaded by that point.
The step fails loudly, prints the state it got stuck in and names the next move
(add it in App Store Connect, or re-run once Apple has processed it), rather
than reporting green for a build nobody can install. A build that processes to
`FAILED` or `INVALID` fails the same way: a build Apple will not hand out cannot
be assigned, and the build number cannot be reused — fix forward.

## Turning it on, in order

1. The workflow changes are on `main`, and the callers pin the tag this
   repository released.
2. The App Store Connect key is stored and the three secrets are set on the app's
   repository.
3. The app record exists in App Store Connect, with the bundle identifier the
   caller passes — an upload with no record fails at Apple, not here — and its
   internal group has "add builds automatically" on, since an internal group
   takes builds only that way.
4. `release.yml` is on the default branch, so merges create tags; a `v*` tag is
   reachable for `marketing-version-from-tag`.
5. Only then `TESTFLIGHT_ENABLED=true`.

Turning the variable on before 2 or 3 produces a loud failure that reads like a
broken pipeline: the job is skipped precisely so a half-configured repository
stays quiet. With a release workflow in place the teeth are sharper — every
merge cuts a tag, so the variable on early means every merge's tag fails at
upload rather than one run going red.

## Signing: two shared certificates

Automatic signing mints a new signing certificate when the runner's keychain
has none — and a hosted runner *always* starts empty, so every publish created a
fresh certificate on the team. Apple caps certificates per account, so once
several apps had each published a few times the quota filled, and thereafter
every archive failed with:

> Choose a certificate to revoke. Your account has reached the maximum number
> of certificates … No profiles for '…' were found.

The fix is to stop minting, for **both** identities the pipeline uses: the
**archive** (`generic/platform=iOS`, automatic style) resolves to an **Apple
Development** identity, and the **export** (`method: app-store-connect`)
re-signs with an **Apple Distribution** identity. So the team shares **one Apple
Development certificate + one Apple Distribution certificate**, each with its
private key, stored as `SIGNING_DEV_CERT_P12` and `SIGNING_CERT_P12` and
imported before the archive. Automatic signing then reuses them and only
refreshes provisioning profiles (which are not capped). Each secret is optional
and skips cleanly when unset.

### Set up, once (Mark's account, one time)

1. **Revoke the auto-minted certificates.** In
   [developer.apple.com](https://developer.apple.com) → *Certificates,
   Identifiers & Profiles* → *Certificates*, revoke every `Created via API`
   certificate the CI minted. Keep the manual `Mark Porter` one if it is still
   wanted.
2. **Create one Apple Development and one Apple Distribution certificate.**
   Both types accept only an **RSA 2048** CSR. Generate each on the machine:
   ```sh
   openssl genrsa -out Development.key 2048
   openssl req -new -key Development.key -out Development.csr -subj "/CN=Shared CI Development"
   # ... and the same with `/CN=Shared CI Distribution`
   ```
   then mint each through the App Store Connect API —
   `POST /v1/certificates` with `certificateType` `DEVELOPMENT` /
   `DISTRIBUTION` and `csrContent` set to the CSR file's PEM, verbatim (not
   base64). The response's `certificateContent` is the DER certificate,
   base64-encoded.
3. **Export each with its private key** as a `.p12` (Keychain Access → the
   identity → *Export 2 items*, with a password), then base64 as one line:
   ```sh
   base64 < Development.p12 | tr -d '\n' && echo
   base64 < Distribution.p12 | tr -d '\n' && echo
   ```
4. Set the three secrets on **each** app repository, exactly like the ASC key:
   ```sh
   gh secret set SIGNING_DEV_CERT_P12 -R mpvii/<app>    # the Development .p12
   gh secret set SIGNING_CERT_P12 -R mpvii/<app>        # the Distribution .p12
   gh secret set SIGNING_CERT_PASSWORD -R mpvii/<app>   # shared by both
   ```
   The `.p12` files now have two homes, like the key: the machine's copy (the
   original) and each repository's secrets. No third copy, never in a ticket,
   log or PR.

### Roll back

Unset the three secrets and the step is a no-op again. If a shared certificate
must never be reused, revoke it in the portal too.

## Prerequisites the workflow cannot create

- The **App Store Connect record** for the bundle id (the API cannot create
  apps) and a tester group.
- The **bundle id registered under the team** — the first signed archive with
  `-allowProvisioningUpdates` registers it and mints the profile.
- Distribution signing with automatic style. Certificates are not stored in the
  repository: with `SIGNING_CERT_P12` and `SIGNING_DEV_CERT_P12` set, the shared
  identities are imported at run time; provisioning profiles are minted by
  `-allowProvisioningUpdates` and
  not kept.

## Versioning this workflow

This repository releases itself: a merge to `main` cuts a tag with the same
action its consumers use. Callers pin that tag, not `@main` — a branch would let
a push here change what every app's release does without a commit in the app,
including a permission change the callers would then have to be widened for.

Moving the callers to a new tag is a deliberate step, taken one repository at a
time, so an interface change never lands on every app at once.

Pin a tag only once it exists. GitHub resolves the `uses:` ref when it loads the
caller, before any job condition, so a caller pinned to a tag that does not exist
yet is rejected whole — the failing job is not the only casualty, the run fails
with a workflow-file error before anything else in it can run.

## Choosing the runner and the Xcode

The runner image decides which Xcodes are installed; `xcode-version` decides which
one archives. Pin both, and pin them to what you build with locally — a different
minor version is the same major but a different compiler, and it shows up as
"works locally, differs from TestFlight" at the worst moment.

```yaml
    with:
      runner: macos-26
      xcode-version: "26.2"   # empty uses the image default
```

The workflow checks the image for `/Applications/Xcode_<version>*.app`, sets
`DEVELOPER_DIR` for the job (no sudo, no `xcode-select`) and prints the version
it selected; if it is not installed it fails and lists what is. A caller cannot
run `xcode-select` inside a reusable workflow, so this input is the only way to
pin the minor.

Bump it when the machine's Xcode moves, and treat that as a deliberate change:
the artifact people install should be built by the compiler they test with.
