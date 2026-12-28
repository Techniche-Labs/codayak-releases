# Security policy

## Supported versions

Only the **latest release** on the [Releases page](https://github.com/Techniche-Labs/codayak-releases/releases/latest) receives fixes. Upgrade by running the new installer over the top — settings, sessions and memories are preserved.

| Version | Supported |
|---|---|
| 1.8.x (latest) | ✅ |
| Earlier | ❌ |

## Reporting a vulnerability

Please **do not** open a public issue for security problems.

Email **contact@technichelabs.com.au** with the subject line `Codayak security report` and include:

- the Codayak version (shown at the bottom right of the Codayak window, or in the installer file name),
- Windows version,
- steps to reproduce, and
- what you believe the impact is (for example: key disclosure, unintended file write outside the working repository, unintended network egress).

You will receive an acknowledgement within **5 business days** and a status update within **14 days**. We will credit you in the release notes when the fix ships unless you ask us not to.

## Verifying what you download

- The installer and application are digitally signed by **TECHNICHE LABS PTY. LTD.** (Authenticode-signed, timestamped). Right-click the `.exe` → **Properties** → **Digital Signatures** to check the signer.
- The **SHA-256** hash of each installer is published on its release page.
- Windows SmartScreen may warn on first run of a new release because it's new. Click *More info* and confirm the publisher is **TECHNICHE LABS PTY. LTD.** before choosing *Run anyway*; if it reads "Unknown publisher", discard the file and download again from this repository only.

## What Codayak sends off your machine

Codayak runs client-side with no account and no server. Network egress is limited to:

1. the LLM, speech, image or search API calls **you** configured, using your existing provider API keys;
2. requests to the **self-hosted servers** you add under **Settings → LLM Providers**, which receive your prompts and files at the address you give them, on your computer or on your network (**Find Servers…** only contacts addresses on your own computer and network, and **Find Databases…** only the server you name, each only when you ask);
3. requests to the **MCP servers** you add under **Settings → Tools**: a program you add runs on your computer, and a server at an `https://` address receives the tool arguments Codayak sends, after you approve each call unless you switch that approval off for that server;
4. any optional integration you switch on (Azure DevOps, GitHub, web search);
5. Team Mode, when you start or join a session: encrypted messages to the Codayaks in that session, and, while you lead one, an announcement on your local network that you can turn off under **Settings → Team Mode**;
6. an update check on startup and then at least once every 24 hours while Codayak runs, carrying exactly two values — a random install identifier created at the first update check and the version number.

Apart from the requests listed above, Codayak does not transmit your files, prompts, conversations, API keys or machine details. Learning-memory text is embedded on-device and stored in a local SQLite file; a lesson's text is sent to your LLM provider only inside a request that uses it. Full detail: [README → Safety and privacy](README.md#safety-and-privacy).

## Scope

In scope: the Codayak application, its installer, and this repository. Out of scope: the third-party LLM, speech, image and search services Codayak calls on your behalf — report those to the respective vendor.
