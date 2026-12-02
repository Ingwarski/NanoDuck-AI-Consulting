# NanoDuck Consulting Group


> **Personal use only.** Business, commercial or professional use, including
> internal company use, requires the repository owner's **prior written permission**.
> Read the [license](LICENSE) or [request permission](https://github.com/Ingwarski/NanoDuck-AI-Consulting/issues/new?title=Business%20use%20permission%20request).

A private consulting workspace that runs on your own macOS, Linux or Windows
computer. Open it in Safari, Chrome, Edge or Firefox, including browsers on
other devices connected to the same private Wi-Fi network.

Conversations, images, settings and instruction history are saved locally.
Consultations use your selected AI subscription and require internet access;
local storage does not imply offline AI inference. Missing provider access is
shown as unavailable, and your question remains saved.

## What the app does

Describe a decision or problem in English or Ukrainian and follow a consultation
with three kinds of participant:

1. **Head Consultant** reads the complete current request, creates individually
   addressed assignments and chooses specialist roles, including a new role when
   the task needs it. The Head coordinates the work and writes the final
   **Consolidated advice**.
2. **Specialist consultants** receive the complete current request plus their own
   role, assignment and relevant evidence. Independent assignments run in parallel;
   assignments with dependencies wait for the needed results.
3. **Critic** reviews the team's results, identifies material defects and issues
   targeted correction orders. Affected consultants must correct the work, give
   an evidence-based objection or identify missing evidence. Critic assesses
   fulfillment; unresolved findings remain explicit in provisional final advice.

The Head and specialists use Codex. Critic can use Codex or Claude Code, according
to your selected subscription, model and reasoning settings. Settings also offers
**1, 2, 3, 5 or Auto specialists**, excluding Head and Critic, and **1, 3, 5 or Auto
review rounds**. Auto specialist count lets Head choose one to five specialists;
Auto review depth lets Head decide when to close, within ten review rounds.
Saved setting and instruction changes apply to future requests; accepted work
keeps its own snapshot.

- **Discussion, Outcome, Sources and Usage** let you follow the exchange, read
  the final advice, inspect supporting links and examine reported model usage.
- **Public web research** can gather current evidence through the Codex research
  route using a minimized public query. The complete private request and discussion
  are excluded from that research call. Claude Critic evaluates supplied evidence
  and has no direct browsing or file tools.
- **Conversations** keeps confirmed messages, source records and image attachments
  locally. You can reopen, export or explicitly delete saved conversations.
- **Browser controls** include light/dark themes, chat navigation arrows, optional
  message sounds, and voice-to-text where the browser supports it.

Each **Send** starts an independent request, even within the same saved
conversation, without earlier requests, other chats or saved memory as context.
Only one consultation can run at a time. **Stop** stops active work, **Continue**
resumes stopped work and **Retry** retries failed or missing work while retaining
confirmed results. **Continue conversation** reopens the input for a new request;
it does not add earlier messages to that request's context.

## Files: supported formats and limits

| Operation | Supported formats | Limits and behavior |
| --- | --- | --- |
| Image upload | JPEG (`.jpg`, `.jpeg`), PNG, WebP | Up to four images per message, each at most 8 MiB. |
| Document or text-file upload | None | PDF, DOC/DOCX, XLS/XLSX, PPT/PPTX, RTF, TXT, Markdown and other documents cannot be uploaded. Paste the relevant text into the message. |
| Other uploads | None | SVG, GIF, HEIC/HEIF, audio, video, archives and all other file formats are rejected. |
| Conversation export | RTF | Includes confirmed messages, roles, timestamps, sources, supported text formatting and tables. Images appear as references, with their files available separately from the conversation. |

**Uploaded images are stored attachments, not visual input to the AI.** Current
provider routes are text-only: participants receive a notice that an image is
attached, but cannot examine its pixels or extract its text. Describe the relevant
image content in your message; uploading a screenshot alone does not give the
consultants its contents.

Image validation checks the actual bytes and supported container structure;
renaming an unsupported file does not make it acceptable. Oversized, malformed
or unsupported images are rejected without discarding the typed draft. Voice
input produces editable text through the browser; it is not an audio-file upload.

## Start

Install Node.js 22.13 or later in the 22 series, or Node.js 24, and Git. Then:

```sh
git clone https://github.com/Ingwarski/NanoDuck-AI-Consulting.git
cd NanoDuck-AI-Consulting
npm ci
npm run setup
npm start
```

The same commands work in macOS/Linux terminals and Windows PowerShell.
Setup asks for a local password of at least 12 characters twice, without echoing
it. It creates separate random encryption/session keys and a local HTTPS
certificate. It never changes your computer's certificate trust settings.

Open the HTTPS address printed by the app. For another device, use the printed
private LAN address on port 3000. The computer running NanoDuck must remain
awake. If its firewall asks, permit access on private networks only. Router port
forwarding is unnecessary.

### Trust the local certificate

Setup prints the location of `trust/nanoduck-local-ca.crt`. Copy **only this
certificate** to devices that will open NanoDuck; verify its SHA-256 fingerprint
against the setup output. Import it as a trusted certificate authority using
your device/browser certificate settings. The password, `config.json` and all
private files under `tls/` stay on the computer running NanoDuck.

- macOS: import the certificate into your login keychain in Keychain Access,
  open its Trust settings and trust it for SSL. Safari and Chrome use the system
  certificate settings.
- Windows: import it into the current user's **Trusted Root Certification
  Authorities** store. Chrome and Edge use Windows certificate settings.
- Linux: use your browser's certificate manager or your distribution's local CA
  trust mechanism. Firefox may require importing it under **Authorities** in
  its certificate settings.
- iPhone/iPad: install the transferred certificate profile, then enable full
  trust for it under Settings → General → About → Certificate Trust Settings.
  Other mobile systems provide certificate installation in their security
  settings.

Reload the exact address printed by NanoDuck after importing the certificate.
Do not share the certificate's private key. If your computer's LAN address
changes or the certificate expires, stop NanoDuck and run:

```sh
npm run setup -- --renew-certificate
npm start
```

The local CA and saved data remain the same. To change a forgotten password,
stop the app and run `npm run setup -- --reset-password`; this also invalidates
existing browser sessions.

### AI subscription

Sign into the bundled Codex CLI on the computer running NanoDuck:

```sh
npx codex login
npm run preflight
```

The application uses the current user's `CODEX_HOME/auth.json`, or the standard
`.codex/auth.json` in their home directory. It makes isolated provider requests;
credentials never go to LAN browsers. The optional Claude Code Critic uses the
current local user's Claude Code subscription sign-in. On the computer running
NanoDuck, from this repository directory, run:

```sh
npm run claude:login
```

Complete the official Claude sign-in, then return to Settings and use **Check
connection**. This refresh preserves your unsaved choices. An existing local
Claude Code subscription sign-in can be reused; signing into the NanoDuck
browser does not authorize Claude Code. If you set `CLAUDE_CONFIG_DIR`, use the
same value for login and the server. Credentials stay in Claude Code's native
protected store; NanoDuck has no browser credential form.

An explicit `CLAUDE_CODE_OAUTH_TOKEN` in the server environment remains an
optional isolated subscription-token mode that takes precedence over native
sign-in. Remove that server environment override to use the native login. Keep
tokens outside the source tree.
API-key, Console-billed and third-party routes cannot be used as fallbacks.
The bundled Claude Code 2.1.280 retains the exact Opus 5 and optional Opus 5.5
choices; no saved model changes automatically. See [exact model settings](docs/model-settings.md)
and the [official authentication guide](https://code.claude.com/docs/en/authentication).

Preflight inspects subscription/catalog availability without starting a model
turn. It does not guarantee future quota. Private instruction copies begin with
the public files in `instructions/` and can be edited with version history in
Settings. Accepted consultations keep their own settings and instruction
snapshots.

## Local data and options

The default data directory is derived from your operating system:

| System | Location relative to your user profile |
| --- | --- |
| macOS | `Library/Application Support/NanoDuck Consulting` |
| Windows | `%LOCALAPPDATA%\NanoDuck Consulting` |
| Linux | `$XDG_DATA_HOME/nanoduck-consulting`, or `.local/share/nanoduck-consulting` |

`NANODUCK_DATA_DIR` chooses another private directory outside the repository.
Keep that setting consistent for setup, start, preflight and recovery. Keys
remain on this computer; encryption does not protect against an attacker who
can read both the data and its keys. Protect the user account and use disk
encryption. Only one NanoDuck process may open a data directory.

| Environment variable | Purpose |
| --- | --- |
| `PORT` | HTTPS port, default `3000` |
| `NANODUCK_HOST` | Listen address, default `0.0.0.0`; use `127.0.0.1` for this computer only |
| `NANODUCK_ALLOWED_HOSTS` | Comma-separated local names/IPs to include during certificate setup |
| `CODEX_HOME` | Directory containing your local Codex subscription sign-in |
| `CLAUDE_CONFIG_DIR` | Optional native Claude configuration/sign-in directory; use the same value for login and server |
| `CLAUDE_CODE_OAUTH_TOKEN` | Optional explicit isolated Claude subscription-token mode |

Set environment variables through your shell or operating system; `.env` files
are not loaded automatically. Never commit credentials or private data.

State is encrypted in SQLite and committed before a successful save is returned.
The initial local store supports up to 128 MiB of serialized state, including
encoded images and instruction history. It rejects writes beyond this limit;
it does not silently discard records. Image uploads are limited to 8 MiB each.

To back up or restore, stop the app first. Use a new destination outside the
repository for each backup:

```sh
npm run recovery -- backup <new-encrypted-file>
npm run recovery -- restore <encrypted-file> --confirm-restore
```

Keep a protected copy of the data directory and its keys separately from the
source checkout. An encrypted recovery file cannot be opened without its
original recovery key. Restore honors deletion records and preserves current
settings/instructions by default. Add `--replace-configuration` only to restore
those too. Recovery files have a 32 MiB limit.

## Browser behavior

Typing, saved conversations, settings, attachments, export and consultation
controls use standard browser APIs. Voice input is an optional enhancement:
browser support, microphone permission and the recognition service determine
availability. Typing always remains available. A browser may send speech to its
recognition service; NanoDuck receives only the transcript you choose to use.
Speech recognition is not guaranteed offline. A voice transcript is never sent
as a consultation automatically.

The interface retains the Electric A v8 visual foundation. Sign-in uses the
local password. Sessions expire 24 hours after sign-in; signing out revokes the
session immediately.

## Development and specification

```sh
npm run check
npx playwright install chromium firefox webkit
npm run test:browsers
npm run design
```

`npm run design` opens the three retained design references at
`http://127.0.0.1:4328/comparison/`. These pages simulate interactions; use the
HTTPS application for real saved work.

- [Product intent](docs/product-idea.md), [requirements](docs/prd.md) and
  [architecture](docs/architecture.md)
- [Design brief](docs/design-brief.md) and [development plan](docs/development-plan.md)
- [SDD manifest](forge/sdd-manifest.json) and [verification evidence](docs/verification.md)
- [Security automation](.github/SECURITY-AUTOMATION.md)

Tests use disposable local data and synthetic provider responses. Browser engine
checks are distinct from native Safari/Edge, physical mobile devices and real
subscription acceptance; the verification document records the actual scope.

### Google Drive and development evidence

The repository's [SDD evidence policy](forge/evidence-policy.json) selects Google
Drive with a **30-day retention policy** for development verification artifacts,
such as test logs, reports and screenshots. Developers configure destination
access privately; copying this repository does not grant access to an existing
evidence store.

**Running NanoDuck does not require Google Drive or a Google account.** The
application stores conversations, attachments and settings in its encrypted local
workspace. This development evidence configuration does not synchronize or back
up those private records to Drive. Use the local recovery commands above for
application backups.

## License and business permission

This publication is offered under the [NanoDuck Personal Use License](LICENSE).
It permits personal, noncommercial use. Business use requires the repository
owner's prior written permission, including internal company use, freelance work,
client consulting, and use in a product or service. Free access or local execution
does not grant business permission.

Contact [Ingwarski](https://github.com/Ingwarski) through a
[business-use permission request](https://github.com/Ingwarski/NanoDuck-AI-Consulting/issues/new?title=Business%20use%20permission%20request)
before starting that use. Keep confidential information out of public issues.

The source is publicly available under these personal-use terms; this is not an
OSI open-source license. Third-party dependencies and separately licensed assets
retain their own licenses and required notices.

This is a [clean republication](docs/republication.md). The current LICENSE defines
the license offered by this publication. Earlier licensing descriptions in retained
engineering records are historical and do not grant additional rights under this
publication.

## Token usage

Open **Usage** within Discussion to inspect the current conversation or all saved
conversations. Separate Codex and Claude summaries show reported input, cache
reads, uncached input and output, with cache creation and reasoning breakdowns
where supplied. Model rows include the selected reasoning effort when known.
Explore request, participant and task groups, repeat work, and the timed call
timeline. Activity counts cover consultant assignments, review rounds, correction
orders, research calls and reported web actions.

Account allowance is displayed separately from conversation token totals. Codex
can refresh native account windows without an inference call; unavailable or stale
readings are labelled. The Claude panel links to its official usage page when
percentage windows are unavailable through the supported local interface.

Retries and failed calls count when usage is reported. Missing historical counts,
attribution and optional metrics stay unknown or partial. Token totals do not
establish exact subscription deductions, charges or physical cache storage. Usage
is encrypted with the private workspace, included in recovery backups and removed
with deleted conversations. See the [dated evidence index](docs/verification.md)
for the scope and limits of existing verification.
