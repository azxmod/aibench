# Privacy

aibench is a tool you point at AI endpoints you already have access to. It
has no account, no backend of its own, and no telemetry: nobody who builds
or publishes aibench receives anything about you, your prompts, or how you
use it. This page spells out what does leave your machine, where it goes,
and what stays behind on disk.

## What leaves your machine

**Your requests go to the endpoints you configured — and only there.**
When you send a message, aibench makes an HTTP request to the `api.base`
of the active profile in your `aibench.yaml`: OpenAI, Anthropic, Microsoft
Foundry, a hosted agent, or a gateway in front of any of them. That
request carries what you would expect it to carry: your prompt file's
instructions and parameters, the conversation so far, your tool
definitions, and the results of any tool calls. The Inspector tab shows
you every one of these requests byte for byte, so nothing is sent that you
cannot read.

**Tools call the addresses you gave them.** A tool with an `http` or `mcp`
binding makes a request to the URL in your tool file when the model calls
it, with the arguments the model supplied. A tool without a binding is
never executed.

What those services do with the data — how long they keep it, whether
they log it, who processes it — is governed by your agreement with each
of them, not by aibench. Their privacy terms apply.

**Two small requests are aibench's own**, and neither carries anything
about you beyond what any HTTP request reveals (your IP address):

- **The update check.** Once a day at most, a released build asks GitHub's
  public API whether a newer release exists. Turn it off under Update
  check in `/settings`.
- **The pricing table.** If you have no local `pricing.yaml`, launch
  fetches the published one from this repository on GitHub so the cost
  rows have rates to work with. Once you have a local file, launch stops
  asking. `aibench pricing update` refreshes that file from the public
  [catwalk](https://github.com/charmbracelet/catwalk) registry, and only
  when you run it.

## How credentials are used

Credentials live in the `.env.*` files your profiles name; you create
those files and aibench only reads them. An API key or token is sent as
the authentication header of requests to that profile's endpoint, and
nowhere else. With Entra ID sign-in or a service principal, aibench asks
Microsoft's identity service for a token for the endpoint you configured,
using the sign-in or app registration you set up.

aibench never writes credentials to disk. They are redacted from the
requests the Inspector shows and are never written to the log.

## What stays on your machine

Everything aibench writes sits beside your `aibench.yaml` — in
`~/.aibench/` (`%USERPROFILE%\.aibench\` on Windows) unless you keep the
config with a project:

- **`settings.json`** — your settings and the profile you last used.
- **Your prompt file** — parameter edits you make in the Prompt tab are
  saved back to it.
- **`update-check.json`** — the time and result of the last update check.
- **`aibench.log`** — only if you turn the app log on (or run with
  `--debug`). It records what the app did: paths, profile names, statuses.
  It is off by default.

Conversations are not saved. They live in memory for the session and are
gone when you quit, clear, or switch profile.

To remove everything aibench has kept, delete that directory. There is
nothing anywhere else to delete.

## Questions

Open an issue at
[github.com/azxmod/aibench/issues](https://github.com/azxmod/aibench/issues).
