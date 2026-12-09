<div align="center">

# AdminForge

**A self-hosted toolbox of sysadmin, IT and security lookups. The work happens on the
instance you run, and four of the tools never leave the page at all.**

Subnets, certificates, DNS, mail records, Windows error codes and the rest of the daily
lookups, in one container you run yourself.

**No sign-up, no accounts, no telemetry.** The JWT decoder, password generator, hash
generator and encoder never send what you type anywhere; the rest run on the
AdminForge instance itself, which is your own when you self-host.

[![CI](https://img.shields.io/github/actions/workflow/status/juandresrodca/AdminForge/ci.yml?branch=main&style=flat-square&label=CI&labelColor=0a0e16&color=9fef00)](https://github.com/juandresrodca/AdminForge/actions/workflows/ci.yml)
[![.NET 10](https://img.shields.io/badge/.NET-10.0%20LTS-9fef00?style=flat-square&labelColor=0a0e16)](https://dotnet.microsoft.com/)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-9fef00?style=flat-square&labelColor=0a0e16)](LICENSE)
[![Container](https://img.shields.io/badge/ghcr.io-adminforge-9fef00?style=flat-square&labelColor=0a0e16&logo=docker&logoColor=9fef00)](https://github.com/juandresrodca/AdminForge/pkgs/container/adminforge)
[![Good first issues](https://img.shields.io/github/issues/juandresrodca/AdminForge/good%20first%20issue?style=flat-square&label=good%20first%20issues&labelColor=0a0e16&color=9fef00)](https://github.com/juandresrodca/AdminForge/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
[![Hacktoberfest](https://img.shields.io/badge/hacktoberfest-welcome-9fef00?style=flat-square&labelColor=0a0e16)](https://github.com/juandresrodca/AdminForge/issues?q=is%3Aissue+is%3Aopen+label%3Ahacktoberfest)
[![All Contributors](https://img.shields.io/badge/all_contributors-3-9fef00?style=flat-square&labelColor=0a0e16)](#contributors)

![Searching the gallery, splitting a /22 in the subnet calculator, copying a link to the result and decoding a Windows error code](docs/img/demo.gif)

</div>

---

## Run it in 30 seconds

```bash
docker run -d --name adminforge -p 8080:8080 ghcr.io/juandresrodca/adminforge:latest
```

Then open <http://localhost:8080>. That is the whole installation: no database, no
accounts, no configuration file, no reverse proxy required to get started.

<details>
<summary>docker compose</summary>

```yaml
services:
  adminforge:
    image: ghcr.io/juandresrodca/adminforge:latest
    ports:
      - "8080:8080"
    restart: unless-stopped
    read_only: true
    tmpfs: [/tmp]
    environment:
      # Homelab? Turn this  on  to let the network tools reach your LAN.
      # Leave it off for anything reachable  from the internet.
      AdminForge__AllowPrivateTargets: "false"
```

</details>

<details>
<summary>From source</summary>

Needs the [.NET 10 SDK](https://dotnet.microsoft.com/download) and nothing else.

```bash
git clone https://github.com/juandresrodca/AdminForge.git
cd AdminForge
dotnet run --project src/AdminForge.Web
```

</details>

Running it for more than yourself, meaning reverse proxy and TLS, the authentication
AdminForge deliberately does not have, the `AllowPrivateTargets` decision, air-gapped
hosts and updates: **[→ Self-hosting guide](docs/self-hosting.md)**.

---

## Why this exists

There are good browser toolboxes already, and they are all aimed at web developers.
Ask one of them how many days are left on a certificate, whether a domain's SPF record
is about to blow the ten-lookup limit, or what `0x80070005` means, and you are back to
five open tabs.

AdminForge is the same idea pointed at **infrastructure work**:

- **Self-hosted, in one container.** Lookups run from your own instance rather than
  through somebody else's website, so the certificate you are checking, the domain you
  are auditing and the token you are decoding are never handed to a third-party toolbox.
- **Honest about where your data goes.** Every tool is labelled `In browser` or
  `Server side`, and anything that could touch a secret is built to run in the browser
  and never make a request at all.
- **No third-party requests of its own.** No CDN, no analytics, no telemetry, no web
  fonts. A tool connects out only when it has to: to the host you are checking, your
  DNS resolver, or, for registration lookups, rdap.org and the registry it redirects
  to. The app itself works air-gapped.
- **Tilted at sysadmins and security**, not at front-end work. That is the whole point.
- **A lookup is a link.** Every server-side tool has a *Copy link* button, so
  `/tools/dns-lookup?Domain=example.com&RecordType=MX` goes in a ticket or a runbook and
  opens with the form filled in. The link never runs anything by itself, and the
  browser-side tools and password fields are never put in a URL.

---

## What is in it

Seventeen tools today, across six categories. Each one has a reference section (inputs,
limits, and whether it makes an outbound request) in the
**[tool reference](docs/tools/README.md)**.

### Network

| Tool | Runs | What it does |
|---|---|---|
| **Subnet calculator** | Server | Network, broadcast, usable range, mask, wildcard and host count for IPv4 and IPv6, plus splitting a block into equal subnets |
| **IP range to CIDR converter** | Server | Covers an IPv4 or IPv6 range with the fewest CIDR blocks, or finds the endpoints of each block |
| **DNS lookup** | Server | A, AAAA, MX, TXT, NS, CNAME, SOA, CAA, SRV and PTR against the system resolver or one you choose |
| **RDAP and WHOIS lookup** | Server | Who registered a domain or owns an IP range, with registration and expiry dates |
| **MAC address and OUI vendor lookup** | Server | The vendor behind a MAC from the embedded IEEE registries, and whether the address is local, randomised or multicast |

### Security

| Tool | Runs | What it does |
|---|---|---|
| **TLS certificate checker** | Server | Real handshake: expiry, chain, SANs, issuer, key strength, signature algorithm and negotiated protocol |
| **HTTP security headers** | Server | Weighted grade across CSP, HSTS, X-Frame-Options and the rest, plus the headers that advertise your stack |
| **JWT decoder** | Browser | Header, claims and expiry, interpreted, and the token never leaves your machine |
| **Password generator** | Browser | Passwords and passphrases from `crypto.getRandomValues`, with the real entropy |
| **Hash generator** | Browser | MD5, SHA-1, SHA-256, SHA-384, SHA-512, and checksum verification |
| **security.txt validator** | Server | Whether a domain publishes an RFC 9116 disclosure contact, and whether it is still in date |

### Windows

| Tool | Runs | What it does |
|---|---|---|
| **Windows error code lookup** | Server | HRESULT, Win32, NTSTATUS, MSI, Windows Update, DISM and Intune codes, with the HRESULT decomposition even for codes not in the dataset |

### Email

| Tool | Runs | What it does |
|---|---|---|
| **SPF, DKIM and DMARC checker** | Server | Whether a domain's mail authentication would actually stop a spoofed message, including the SPF ten-lookup limit |

### Encoding and Ops

| Tool | Runs | What it does |
|---|---|---|
| **Encoder and decoder** | Browser | Base64, base64url, percent-encoding, hex and HTML entities, UTF-8 correct |
| **Cron expression parser** | Server | Field-by-field explanation and the next runs in the time zone you pick |
| **Uptime and SLA calculator** | Server | Converts an availability target into the downtime it allows, and downtime back into availability, against the common nines |
| **Storage and data-rate converter** | Server | Converts decimal and binary storage units and bit and byte rates, and estimates transfer time |

![The tool gallery, grouped by category](docs/img/gallery.png)

<div align="center">
<img src="docs/img/tls-checker.png" alt="The TLS certificate checker showing a certificate's expiry, chain and negotiated protocol" width="49%">
<img src="docs/img/windows-error-code.png" alt="The Windows error code lookup decomposing an HRESULT" width="49%">
<img src="docs/img/cron-parser.png" alt="The cron expression parser explaining each field and listing the next runs in Europe/Dublin" width="49%">
<img src="docs/img/jwt-decoder.png" alt="The JWT decoder showing a token's header and claims, decoded in the browser" width="49%">
</div>

---

## Add a tool in 15 minutes

This is the part the architecture is built around. **Adding a tool touches nothing
else**: no registration, no route, no core file, no CSS.

```powershell
./tools/new-tool.ps1 -Name "MAC address lookup" -Category Network
```

That writes three files in one new folder, and the tool already appears in the gallery
and already passes CI. Then you describe the inputs:

```csharp
[ToolField("MAC address", Placeholder = "00:1A:2B:3C:4D:5E", Required = true, MaxLength = 64)]
public string Address { get; set; } = string.Empty;
```

…and return structured blocks:

```csharp
return ToolResult.Build()
    .Status(ResultStatus.Ok, vendor.Name, $"OUI {mac.Oui}")
    .KeyValues("Address", kv => kv
        .Add("Normalised", mac.ToString(), monospace: true)
        .Add("Locally administered", mac.IsLocal ? "yes" : "no"))
    .ToResult();
```

You never write HTML. The form is generated from the attributes, the results are
rendered by the core, and your tool looks exactly like every other one.

**→ [CONTRIBUTING.md](CONTRIBUTING.md)** has the full walkthrough.<br/>
**→ [ARCHITECTURE.md](ARCHITECTURE.md)** explains how the registry, the form generator<br/>
and the SSRF guard fit together.<br/>
**→ [SUPPORT.md](SUPPORT.md)** is where to take a question instead: getting it running,<br/>
a tool answering wrongly, or something that should not be public.

### Good first issues

Twenty tools are specified and waiting, each with acceptance criteria already
written. Comment on one and it is yours.

**[→ The roadmap](docs/ROADMAP.md)**: all twenty grouped by category, with an
effort estimate on each and a shortlist of the five shortest paths from `git clone` to
a merged pull request.

**[→ Browse the `good first issue` list](https://github.com/juandresrodca/AdminForge/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)**,
the same set sorted by GitHub rather than by category.

---

## Configuration

Set through `appsettings.json` or `AdminForge__*` environment variables.

| Setting | Default | What it does |
|---|---|---|
| `AllowPrivateTargets` | `false` | Lets server-side tools reach private, loopback and link-local addresses. **Homelab only**: an internet-facing instance with this on is an open proxy into your network. |
| `ToolTimeoutSeconds` | `15` | Budget for a single tool run. |
| `MaxResponseBytes` | `2097152` | Ceiling on any fetched response body. |
| `MaxRedirects` | `5` | Redirects followed, each re-validated. |
| `BlockedHosts` | `[]` | Extra hosts to refuse, including their subdomains and the addresses they resolve to. |
| `TrustedProxies` | `[]` | Reverse proxies (IPs or CIDR ranges) whose `X-Forwarded-For` is believed. Loopback is always trusted. |
| `InstanceBanner` | none | Notice shown on every page, e.g. to mark a public demo. |
| `RateLimit__PermitLimit` | `30` | Tool runs allowed per client, per window. |
| `RateLimit__WindowSeconds` | `60` | Length of that window. |

The container listens on 8080. A platform that assigns the port through a `PORT`
environment variable (Vercel, Render, Railway and similar) is honoured without any
change to the image.

Invalid values fail at startup rather than at the first request.
[docs/self-hosting.md](docs/self-hosting.md) covers which of these actually matter for
a given deployment, and why an instance reachable from a network wants a reverse proxy
in front of it.

---

## Security

AdminForge holds no accounts and no data, so the interesting surface is narrow, but
six of its seventeen tools fetch a target you supply, which is server-side request
forgery by design. That is handled once, in the core, and every tool inherits it:

- Private, loopback, link-local (including cloud metadata at `169.254.169.254`),
  carrier-grade NAT and unique-local addresses are refused unless the operator opts in
- A name resolving to a mix of public and private addresses is refused outright, and that
  is a DNS-rebinding vector
- Every redirect hop is re-validated, and the socket refuses a private address even if
  DNS changes mid-flight
- A strict content security policy with no inline script or style and no third-party
  origins, and a per-client rate limiter on tool execution

The ranges that are refused, which tool takes which path, what `AllowPrivateTargets`
changes and the limitations that remain are written out in
[docs/security-model.md](docs/security-model.md); the implementation is in
[ARCHITECTURE.md](ARCHITECTURE.md#security). To report a vulnerability, see
[SECURITY.md](SECURITY.md).

Decisions that are easy to undo by accident are written down rather than remembered:
[docs/discoverability.md](docs/discoverability.md) records where AdminForge is listed,
which lists it has been submitted to and why it has not been sent anywhere else yet,
and checks the repository against each list's entry rules before anything is sent.

---

## Built with

.NET 10 · ASP.NET Core MVC · [DnsClient.NET](https://github.com/MichaCo/DnsClient.NET) ·
[Cronos](https://github.com/HangfireIO/Cronos). No front-end framework, no bundler, no
`node_modules`, because the browser modules are plain ES modules using platform APIs.

## Contributors

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="16.66%"><a href="https://github.com/lolcubaba31"><img src="https://avatars.githubusercontent.com/u/210286718?v=4?s=90" width="90px;" alt="lolcubaba31"/><br /><sub><b>lolcubaba31</b></sub></a><br /><a href="https://github.com/juandresrodca/AdminForge/commits?author=lolcubaba31" title="Code">&#128187;</a></td>
      <td align="center" valign="top" width="16.66%"><a href="https://github.com/yeab-tatek"><img src="https://avatars.githubusercontent.com/u/193041579?v=4?s=90" width="90px;" alt="yeab-tatek"/><br /><sub><b>yeab-tatek</b></sub></a><br /><a href="https://github.com/juandresrodca/AdminForge/commits?author=yeab-tatek" title="Code">&#128187;</a></td>
      <td align="center" valign="top" width="16.66%"><a href="https://github.com/tuncaypeker"><img src="https://avatars.githubusercontent.com/u/16236634?v=4?s=90" width="90px;" alt="tuncaypeker"/><br /><sub><b>tuncaypeker</b></sub></a><br /><a href="https://github.com/juandresrodca/AdminForge/commits?author=tuncaypeker" title="Code">&#128187;</a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

[lolcubaba31](https://github.com/lolcubaba31) wrote the security.txt validator in
[`63c0733`](https://github.com/juandresrodca/AdminForge/commit/63c0733) on 15 September 2026,
closing [#37](https://github.com/juandresrodca/AdminForge/issues/37).
[yeab-tatek](https://github.com/yeab-tatek) wrote the uptime and SLA calculator in
[#47](https://github.com/juandresrodca/AdminForge/pull/47), merged on 31 October 2026.
[tuncaypeker](https://github.com/tuncaypeker) wrote two: the IP range to CIDR converter in
[#62](https://github.com/juandresrodca/AdminForge/pull/62), merged on 17 November 2026, and
the storage and data-rate converter in
[#63](https://github.com/juandresrodca/AdminForge/pull/63), merged on 20 November 2026.
All four arrived through the good first issues the badge row links to.

Every contributor gets credited here, whatever the contribution:
[all-contributors](https://allcontributors.org) counts documentation, bug reports,
design and ideas alongside code.

> `.all-contributorsrc` lists the same three contributors as the table, so
> `npx all-contributors-cli add <login> <type>` adds the next one without dropping anyone.

## Changelog

Every release is documented in [CHANGELOG.md](CHANGELOG.md), including the tools
currently accepted into the roadmap and open for contribution.

## Licence

[MIT](LICENSE) © Juan Andres Rodriguez

---

<div align="center">

**If AdminForge saves you a tab, a terminal or an argument with a certificate, ⭐ star it.**

That is genuinely how a project like this finds the people who would contribute to it.

</div>
