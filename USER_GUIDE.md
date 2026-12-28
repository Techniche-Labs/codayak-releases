<p align="center">
<img src="docs/images/coda-devbot.png" alt="Codayak — the devbot" width="90">
</p>

<h1 align="center">Codayak — User Guide</h1>

<p align="center"><strong>The full reference for everyday use of Codayak — every feature, setting and workflow in one place.</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows-0078d4" alt="Platform: Windows">
  <img src="https://img.shields.io/badge/.NET-8-512bd4" alt="Built on .NET 8">
  <img src="https://img.shields.io/badge/licence-free%20for%20personal%20%26%20commercial%20use-2ea44f" alt="Licence: free for personal and commercial use">
<img src="https://img.shields.io/badge/version-1.8.0-informational" alt="Version 1.8.0">
</p>

For a short overview of what Codayak is and why you'd use it, see [README.md](README.md).

If you're brand new, start with **[Get running fast](#get-running-fast)** below — it gets you to a working setup in a few minutes and tells you which options are worth switching on first. Everything after that is reference material you can dip into as you need it.

---

**Getting started** — [Get running fast](#get-running-fast) · [Set up for efficient use](#set-up-for-efficient-use) · [Set up for a development team](#set-up-for-a-development-team-azure-devops-or-github) · [Check your systems for security openings](#check-your-systems-for-security-openings) · [The activity bar](#the-activity-bar) · [The toolbar](#the-toolbar) · [Chat](#chat) · [Working with a repository](#working-with-a-repository) · [Tools](#tools) · [Session task list](#session-task-list) · [Operations](#operations) · [Bookmarks](#bookmarks) · [Settings → Testing](#settings--testing-accounts-databases-and-contact-details)

**Feature reference** — [The Coordinator](#the-coordinator-multi-file-builds) · [Learning Memory](#learning-memory) · [Trust Engine](#trust-engine-verification) · [Repository intelligence](#repository-intelligence) · [Team Mode](#team-mode) · [Image generation](#image-generation) · [Speech and Conversation Mode](#speech-tts-stt-conversation-mode) · [Meeting Assistant](#meeting-assistant) · [DevOps integration](#devops-integration) · [Skills](#skills) · [Database execution](#database-execution) · [Research panel](#research-panel) · [Workers](#workers) · [Self-Hosted LLMs](#self-hosted-llms) · [Git tools](#git-tools) · [MCP Servers](#mcp-servers)

**Reference** — [Help section](#help-section) · [Settings reference](#settings-reference) · [Keyboard shortcuts](#keyboard-shortcuts) · [Versioning](#versioning) · [Running Codayak without the window](#running-codayak-without-the-window) · [Troubleshooting](#troubleshooting) · [Where things live on disk](#where-things-live-on-disk) · [Glossary](#glossary)

---

## Get running fast

The goal of this section: from a fresh install to genuinely useful in about five minutes. Codayak needs two things to be fully capable — an **LLM provider key** (essential) and a **web-search provider** (needed for web searching) — then a couple of options are worth switching on before you start.

On first launch Codayak opens the **Welcome to Codayak** window, which collects both in one place: the licence sentence with a **View EULA** link, an **LLM provider** section (provider and API key, with a **Get an API key** link to that provider's key page; Microsoft also asks for its **Endpoint**), and a **Web search** section (provider and key, with a **Get an API key** link beside the key box). You do not choose a model here: Codayak starts on the provider's most economical model that can use tools (Claude Haiku for Anthropic), and you can change it on the toolbar at any time. **Get Started** saves what you entered — a box left blank keeps what is already saved; closing the window saves nothing. The window comes back on any later launch where no LLM provider has a key. Everything it asks for can also be entered later under **Settings**, which is what the steps below describe.

When the Welcome window closes, Codayak offers a **guided tour**: a short walk around the toolbar, the activity bar and the Settings tabs you are most likely to need, with a balloon at each stop. Setting up worker models is one stop. **Skip Tour** ends it at any point, and **Back**, **Next** and **Finish** move through it; Enter does what **Next** does, Escape skips and Alt+Left goes back. The tour is saved per profile, so it runs once. When a later version adds stops, you are offered a shorter **What's new** tour of only those, with **Take the Full Tour** at the end. You can take the full tour again at any time with **Take the Tour** on the Help page.

### 1. Add an LLM key

Nothing works until Codayak can reach a model.

1. Open **Settings** (⚙ in the activity bar) → **LLM Providers**, paste an API key for at least one provider; it is saved when you leave the box. Any one will do.
2. Pick a provider and model in the top toolbar. Until you choose, a provider starts on its most economical model that can use tools. Codayak remembers your choice across restarts.

**Where to get a key** — sign up with the provider, add billing if it asks, and create a key in its developer console:

| Provider | Where to get the key |
|---|---|
| **Anthropic** | [console.anthropic.com](https://console.anthropic.com) → **API Keys** → *Create Key* |
| **OpenAI** | [platform.openai.com](https://platform.openai.com) → **API keys** → *Create new secret key* |
| **Google (Gemini)** | [aistudio.google.com](https://aistudio.google.com) → **Get API key**. Older keys that start with `AIza` no longer work with Gemini, so create a new one there. |
| **xAI (Grok)** | [console.x.ai](https://console.x.ai) → **API Keys** |
| **Microsoft (Foundry)** | [ai.azure.com](https://ai.azure.com) → your Foundry resource → its key and its endpoint address. Codayak also needs the **Endpoint**, so copy both. Deploy at least one model there first: **Fetch Latest** lists only the models you have deployed. |
| **MiniMax · Moonshot · Zhipu** | Each provider's developer console → API keys |

The key is a long string (often starting `sk-`). Treat it like a password: paste it into Codayak and store it nowhere else — it lives only in your local settings file and is sent only to that provider. Codayak connects to eight providers directly; your key goes only to the provider.

**Want to run a model yourself?** Codayak also talks to models on your own machine or network — Ollama, LM Studio, vLLM, llama.cpp and similar — through **Self-Hosted LLMs** at the bottom of **Settings → LLM Providers**. No cloud key is needed; see [Self-Hosted LLMs](#self-hosted-llms).

More detail: **[LLM Providers](#llm-providers)** and **[LLM Models](#llm-models)** in the Settings reference.

### 2. Add web search — needed for web searching capability

Codayak's `SearchInternet` tool needs a **web-search provider**. Without one it returns *"No web search provider is set up, so add a key in Settings → Web Search."* and searches nothing at all. Web search is the model's only window onto anything after its training cut-off — current library versions, API changes, today's error messages, release notes — so treat it as part of standard setup, not an optional extra.

1. Open **Settings → Web Search** and pick a **Search provider**. The choices, in order: **LLM Provider**, **Serper**, **Tavily**, **SerpAPI**, **Brave**, **Microsoft Web IQ**.
   - **LLM Provider** uses your chat provider's own server-side web search (Anthropic, OpenAI, xAI and Google offer one), so **no separate search key is needed** — this is the default whenever your LLM provider supports it. Image search is not available through this path.
   - The others each need **one API key**. Click **Get an API key** beside the key box to open that provider's key page, paste the key, and move to another box; the key is saved at once. Serper is the default when your LLM provider has no search of its own; with **Microsoft** as your LLM provider, **Microsoft Web IQ** is chosen instead (it needs its own Web IQ key).
2. The **Status** line reads **Configured** once the selected provider has what it needs.

Fetching a direct URL you hand Codayak still works without a search provider — that path fetches the page in real Chrome and calls no search API.

More detail: **[Web Search](#web-search)** in the Settings reference.

### 3. Other options worth switching on

- **Learning Memory** — **on by default** (the switch is **Settings → Memory → Enable Learning Memory**). It runs on your computer and improves as you use Codayak: Codayak learns from repeated failures and from anything you tell it to "remember", and surfaces those lessons automatically on later turns. The on-device embedder (~34 MB) that powers memory relevance downloads automatically on first launch; if it ever needs a manual retry, use **Download Now** at **Settings → General → Embedding Model**. More detail: [Learning Memory](#learning-memory).
- **Trust Engine** — Codayak reviews its own change before it hands over: when **Self-verify** lets the review run, a change to your code is verified and what it finds is fixed, within the **Rounds** and **Fix down to** limits on **Settings → Trust Engine**. **Self-verify** starts at **Conservative**: Codayak checks its own larger changes automatically, which uses some tokens. Set it to **User Prompted** to have it check only when you ask, raise it to Standard to have every proved, non-trivial change checked, or to Pedantic to have every change checked. You can always ask Codayak to "verify this". More detail: [Trust Engine](#trust-engine-verification).
- **Speech, images, DevOps** — add keys in **Settings → Audio Models**, **Settings → Visual Models** and **Settings → DevOps** as you need them. More detail: [Speech](#speech-tts-stt-conversation-mode) · [Image generation](#image-generation) · [DevOps integration](#devops-integration).
- **Choose your tools** — every enabled tool uses a little of the context window. Switch off what you do not use in **Settings → Tools**. More detail: [Tools](#tools).

### 4. Basic usage

- **Chat** — press **Ctrl+Enter** to send (**Enter** inserts a new line; swap them in **Settings → Hot Keys**). Drag files in, or paste an image, to attach — hover an attached image's chip for a thumbnail. More detail: [Chat](#chat).
- **Ask Codayak about Codayak** — Codayak can read its own README and user guide (that's the `ReadHelpDoc` tool), so questions like *"what can you do?"*, *"how do I turn on Learning Memory?"* or *"how do I set up a second provider?"* are answered from the real documentation, in chat, without you hunting through Settings. It is the fastest way to learn the app.
- **Point it at code** — **Select Repo** on the blue bar, then tick **Write to Repo** when you want Codayak to edit files. Codayak scans the folder (respecting `.codaignore`) and builds a source-code map. Leave **Write to Repo** *off* while you're getting comfortable — Codayak can still read, search, build and test, but can't modify anything. More detail: [Working with a repository](#working-with-a-repository).
- **Every change is reversible** — with **Write to Repo** on, every write is backed up to `.coda/backups/` first and shown as a side-by-side diff; ask Codayak to roll back if you don't like a change. Creating a file can never silently replace an existing one, either — see [Backups](#backups). More detail: [Diff view](#diff-view) and [Backups](#backups).
- **Help is always at hand** — the **❓** icon opens the README, this guide and the licence; **⚙ Settings** holds everything configurable.

That's the whole getting-started arc. The rest of this guide is per-feature depth.

---

## Set up for efficient use

Codayak spends tokens in three places: the standing part of every request (the system prompt, the tool list and the repository map), the conversation itself, and background work such as verification, memory and summaries. These steps keep each of them as small as the work allows, without switching anything useful off.

### 1. Choose the main model and its effort

- Pick the strongest model you are happy to pay for in the toolbar. It reads your code, plans and writes the changes, so its quality decides the quality of the work.
- For a model that takes an effort level, **Effort** **Medium** suits everyday work. Use **High** or **xHigh** for hard design or debugging, and **Low** for quick questions.
- You can change the model within a provider at any time and the conversation carries over. Changing the provider needs **Reset Session**.

### 2. Add one or two worker models

With no worker models, your main model also does every background task, at its own price. A lower-cost worker model takes that work instead.

1. Open **Settings → Worker Models**.
2. In **Model Prices**, double-click a lower-cost model from a provider you already have a key for. It becomes a worker model with its details filled in.
3. Leave the **Worker selection policy** on **Balanced**: the cheapest worker model takes short decisions and summaries, and the best one takes research, verification and writing.

A self-hosted model can be a worker model and counts as free. If a worker model fails, the next one, and finally your main model, takes the task, so nothing is lost by adding one. See [Workers](#workers).

### 3. Let the prompt cache work

The provider bills the repeated start of each request at a lower rate while it is cached. Codayak manages the cache for you; these habits help it:

- **Keep one conversation for one piece of work.** Each request in a conversation reuses what the previous one cached.
- **Use Reset Session when you move to unrelated work.** It keeps your system prompt and repository, and the next conversation starts small.
- **Change the system prompt between pieces of work, not during one.** A change to it makes the next request write the cached start again.
- **Check the hit rate.** Hover over the context meter to see how much of your input was read from the cache, for the last exchange and for the session.

See [Prompt caching and cost](#prompt-caching-and-cost).

### 4. Keep the standing prompt small

- **Switch off tools you never use** in **Settings → Tools**. Every enabled tool is described in every request. On Anthropic models, less-used tools already load only when needed (**Load less-used tools on demand**, on by default).
- **Leave generated and vendored folders out of the map.** Add them to `.codaignore` at the repository root; in a git repository, files your `.gitignore` excludes are already left out. A large repository switches to a smaller map on its own (**Skeleton threshold percent** on **Settings → Code Map**, default 25).
- **Attach only the system prompt files you need.** Each one is sent with every message.

### 5. Let workers shorten large results

With a worker in the pool that costs no more than your main model, a very large tool result, such as a long log or a big search, is replaced in the conversation by a short digest, and the full text stays one step away. **Digest large results on a worker** is on by default under **Settings → Tools → Advanced**. See [Advanced limits](#advanced-limits).

### 6. Verify when it matters

- **Self-verify** starts at **Conservative**: Codayak checks its own larger changes automatically, which uses some tokens, and any change when you ask, for example *"verify this"*. Set it back to **User Prompted** on **Settings → Trust Engine** to have Codayak check only when you ask.
- The default depth, **Light**, suits everyday changes. Ask for **Balanced** or **Deep** before a release.
- Ask for a *token-free check* after a small change: it builds, tests and scans without asking a model. See [Token-free check](#token-free-check).
- A check that would use more than **Warn above tokens** (default 250,000) says so in the chat before it runs, and you can cancel it.

### 7. Keep the rest at their defaults

- **Learning Memory** is on by default and saves repeating the same mistake.
- **Web search** with **LLM Provider** uses your chat provider's own search, so no separate key or bill is needed.
- **Auto-save** and **Restore Session** carry a piece of work across days as a short summary instead of the whole transcript. See [Restore Session](#restore-session).
- On a **self-hosted model**, Codayak switches to a compact prompt by itself when the full one would crowd the model's window. See [Compact prompt for self-hosted models](#compact-prompt-for-self-hosted-models).

---

## Set up for a development team (Azure DevOps or GitHub)

These steps connect Codayak to the way a team already works: a local clone of the repository, work items or issues, pull requests, shared coding rules and test environments. Do them once per machine; the rules can be shared through the repository.

### 1. Open your local clone

1. Select **Select Repo** on the blue bar and choose the folder of your local clone.
2. Leave **Write to Repo** off while you look around. Codayak can still read, search, build and test.
3. Tick **Write to Repo** when you want Codayak to change files. Every file Codayak writes is backed up to `.coda/backups/` before it changes, and each change is shown as a side-by-side diff. Switching a Git branch is the exception: Git itself is the safety net there.

Codayak adds `.coda/` and `.codaignore` to the repository's local exclude file (`.git/info/exclude`), so they never appear as changes; your `.gitignore` is not edited.

**Branches and commits.** With **Write to Repo** on, Codayak can create and switch branches and commit the files it changed in the session, when you ask. It never pushes, pulls, merges or rebases: you push the branch and open the pull request. See [Git tools](#git-tools).

### 2. Connect Azure DevOps or GitHub

Open **Settings → DevOps** and fill in the side for your platform. You can add several connections, for example one per project, and select the one to use.

| Platform | What to enter | Token |
|---|---|---|
| **Azure DevOps** | **Name**, **Organisation**, **Project**, **PAT** and the default repository | In Azure DevOps: your avatar → **Personal access tokens** → **New Token**. Set **Organization** to this organisation, not *All accessible organizations*. Grant **Work Items (Read, write, & manage)** and **Code (Read)**, and **Wiki (Read & write)** if you use the wiki tools. |
| **GitHub** | **Name**, **Repository** (`owner/repo`) and **PAT** | On GitHub: **Settings → Developer settings → Personal access tokens** → **Generate new token** (classic). Grant the **repo** scope. |

The token is shown once, so copy it before you close the page. See [Credentials](#credentials).

### 3. Share the team's rules

Codayak writes code to your **Coding Style Rules** and reviews pull requests to your **Pull Request Review Rules**, both on **Settings → DevOps**.

1. Select **Generate from Repository…** under **Coding Style Rules**. A worker reads the code and writes down the rules it already follows. Edit the result to match what the team agrees.
2. Do the same for the **Pull Request Review Rules**, or start from the built-in set.
3. Select **Export…** to save each set as a `.md` file, and commit it with the repository. Teammates load it with **Import…**.

Optionally, add a `REVIEW.md` at the repository root with what reviewers care about. Paths under its **## Needs a person** heading, such as the installer or the release scripts, are always flagged for a person when a change touches them. See [Repeat checks and work in progress](#repeat-checks-and-work-in-progress).

### 4. Add the team's wiki

Select **📖 Add Ref Wiki** in the system prompt area and choose the connection. Codayak learns which pages exist and reads them when a question needs them. See [Reference wikis](#reference-wikis).

### 5. Register test sign-ins and databases

On **Settings → Testing**:

- Add a **test account** for each site Codayak signs in to while it tests a web page or app. The assistant types the details through placeholders and never sees the password.
- Add each **test database** by name. A new database is **Read-only** and runs **Without asking**; untick **Read-only** only for a database Codayak may change.

See [Settings → Testing](#settings--testing-accounts-databases-and-contact-details).

### 6. Everyday flow

1. **Start from the work item.** Say *"work on work item 1234"* (or *"issue 56"* on GitHub). Codayak reads the item, its comments and attachments, and shows its number on the blue bar and in the window title.
2. **Let it make the change.** Codayak edits the code, builds and runs the tests, and verifies its work when you ask or when **Self-verify** allows.
3. **Update the item.** Ask it to comment with what changed and how to test it, or to move the item's state.
4. **Commit, push and open the pull request.** Ask Codayak to create a branch and commit; you push and open the pull request.
5. **Review pull requests.** Say *"review pull request 789"*. Codayak reads the changes, posts comments on the lines that break your review rules and can record a vote.
6. **Continue tomorrow.** With **Auto-save** on, **Restore Session** brings the work back as a short summary, with the work item's number.

### 7. Work as a team of Codayaks

Several Codayak instances on your network, for example an analyst, a developer and a tester, can work on one goal, each with its own role. See [Team Mode](#team-mode).


---

## Check your systems for security openings

Codayak is your guide and instructor for securing your servers, the websites that run on them and your network. It tells you what to check, reads the results, explains what it finds and shows you how to lock each opening down. You run each check and give Codayak the result, so nothing happens on a server without you. Check only systems you own or are authorised to check.

### 1. Choose a private model

The work involves server names, addresses and configuration, so use a model whose terms suit that data.

- **Microsoft (Foundry).** A model you deploy in your own Azure resource. Microsoft states that your prompts and replies are not available to other customers, to OpenAI or to other model providers, and are not used to train models without your permission. Prompts that Microsoft's abuse monitoring flags may be kept for review. Choose a regional deployment to keep processing in the region you need. Enter the **API key** and **Endpoint** under **Settings → LLM Providers → Microsoft (Foundry)** and click **Fetch Latest**: your deployments are listed.
- **A self-hosted model** keeps everything on your own network. See [Self-Hosted LLMs](#self-hosted-llms).

To read a screenshot, the model must accept images. Pasted text works with any model. Leave **Write to Repo** off while you check, and register any password with `/secret`.

### 2. Describe what you run

Each quoted block in this chapter is a message to type into the Codayak chat. Start a new chat and list your public websites and the servers behind them, for example:

> We have three public websites, www.example.com.au, portal.example.com.au and api.example.com.au, on two Windows servers, WEB01 and WEB02, with IIS. The portal is an ASP.NET application. Help me check them for openings, starting with the most exposed.

### 3. Check each server's patch level

On each public-facing server, open PowerShell as an administrator (right-click **Start** and choose **Terminal (Admin)** or **Windows PowerShell (Admin)**; these commands do not work in a Command Prompt window) and run these five commands one at a time: paste a command, press Enter, then the next. Then paste the results, or a screenshot of them, into the chat. Each is a single line and only reads; none of them changes anything. They work on Windows Server 2016 and later.

1. Windows version, build and last restart:

```powershell
$os = Get-CimInstance Win32_OperatingSystem; $cv = Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion'; "$env:COMPUTERNAME | $($os.Caption) | build $($cv.CurrentBuildNumber).$($cv.UBR) | last restart $($os.LastBootUpTime.ToString('yyyy-MM-dd HH:mm'))"
```

2. Whether a restart is waiting:

```powershell
"Restart waiting: $((Test-Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending') -or (Test-Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired'))"
```

3. .NET Framework file versions:

```powershell
Get-Item "$env:windir\Microsoft.NET\Framework*\v*\System.Web.dll" | ForEach-Object { "$($_.VersionInfo.FileVersion)  $($_.DirectoryName)" }
```

4. Installed updates, newest first:

```powershell
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 15 HotFixID, Description, InstalledOn
```

5. Windows Update history (result 2 = installed, 4 = failed):

```powershell
(New-Object -ComObject Microsoft.Update.Session).CreateUpdateSearcher().QueryHistory(0, 200) | Where-Object { $_.Title -match 'KB\d+' -and $_.Title -notmatch 'Defender' } | Select-Object -First 12 | ForEach-Object { "$($_.Date.ToString('yyyy-MM-dd'))  result=$($_.ResultCode)  $($_.Title)" }
```

Together they take a few seconds and fit on one screen, so one copy or one screenshot covers all five. Windows and .NET Framework are patched by separate updates, so the check reports both.

With the results in the chat, name the server and ask which security updates are missing and whether it needs a restart. Start this message, and the ones in steps 4 to 6, with *Load the Security review skill.* so that any commands Codayak gives you come as single lines, each in its own block with a Copy button. Codayak looks up Microsoft's current security updates, which needs a web-search provider (see [Add web search](#2-add-web-search--needed-for-web-searching-capability)), and answers for each known flaw: exposed, not exposed or cannot tell, with the updates and versions it compared and what to do first. A fix that is installed but waiting on a restart is not active: restarting IIS is not enough. Confirm the result in Windows Update or WSUS before you sign it off.

### 4. Check each website from the outside

> Load the Security review skill. Open www.example.com.au and check what it gives away: server and framework version headers, security headers, cookie settings, and whether /.git/HEAD, /.env, /web.config, /trace.axd or /elmah.axd can be reached.

Codayak opens the site in its test browser and reads the responses. Cookie and token values are masked before the model sees them, and Codayak asks before it opens a site it has not visited in this session. See [Debugging a web page](#debugging-a-web-page).

### 5. Check what each server has open

Run these two commands in PowerShell on each server, one at a time. Each only reads.

1. Ports the server is listening on, and the program behind each:

```powershell
Get-NetTCPConnection -State Listen | Sort-Object LocalPort | ForEach-Object { "$($_.LocalPort)  $($_.LocalAddress)  $((Get-Process -Id $_.OwningProcess).Name)" } | Select-Object -Unique
```

2. Firewall rules that let traffic in:

```powershell
(New-Object -ComObject HNetCfg.FwPolicy2).Rules | Where-Object { $_.Enabled -and $_.Direction -eq 1 -and $_.Action -eq 1 -and $_.Protocol -in 6, 17 -and $_.Name -notlike '@{*' } | ForEach-Object { "$(if ($_.Protocol -eq 6) { 'TCP' } else { 'UDP' })  ports=$($_.LocalPorts)  $($_.Name)" } | Sort-Object -Unique
```

These lists can be long. Copy each result and paste it into the chat.

Then check from outside. On a computer outside your network, such as a laptop on a phone hotspot, turn off any VPN first (a computer on your office network or VPN sees more than the internet does), open PowerShell, put your own address in place of www.example.com.au and run this. It takes about half a minute.

```powershell
$target = 'www.example.com.au'; 21, 22, 23, 25, 80, 135, 443, 445, 1433, 3306, 3389, 5985, 5986, 8080, 8443 | ForEach-Object { $c = New-Object Net.Sockets.TcpClient; try { $open = $c.ConnectAsync($target, $_).Wait(2000) -and $c.Connected } catch { $open = $false }; $c.Close(); "$target  $_  $(if ($open) { 'OPEN' } else { 'closed' })" }
```

If your site is behind a content delivery network such as Cloudflare, this check sees that network's ports, not your server's, and extra web ports such as 8080 and 8443 can show OPEN. To check the server itself, run the command again with the server's own public IP address in place of the site name.

Paste all three results and ask what should not be reachable and how to close it. Codayak tells you what to close, why, and the setting or command that closes it. Run the checks again afterwards and Codayak confirms it is closed.

### 6. Read the logs

IIS logs are too large to paste or attach. Put them in a folder and open the folder in Codayak:

1. Copy the logs from `C:\inetpub\logs\LogFiles` and `C:\Windows\System32\LogFiles\HTTPERR` into a new folder, for example `C:\LogCheck`.
2. Choose **Select Repo** and pick that folder. Leave **Write to Repo** off.
3. Ask Codayak to search the logs for requests that look like exploitation attempts since a date you give, and to list each source address, what it asked for and what the server answered.

Codayak searches the files where they are and reads only the lines that matter, so it works however large the logs are.

### 7. Check your code

With the repository selected:

> Tell me which projects are ASP.NET applications on .NET Framework, list every web.config that sets a fixed machineKey or turns on debug or trace, and run the Trust Engine over the whole repository.

The [Trust Engine](#trust-engine-verification) audits every package for published vulnerabilities and scans the code for injection, path traversal, unsafe deserialisation, weak cryptography and hard-coded secrets, each finding with its file and line. For a deeper read of the code that handles input, type *Load the Security review skill and review the code that handles user input, sign-in, file uploads and SQL.*

### 8. If you find something

Do not wipe or rebuild the server yet. Start a new chat and type, for example:

> Load the Cyber investigation skill. I think WEB01 has been broken into. Help me contain it, keep the evidence and work out what was reached.

A skill is loaded by asking for it in the chat, as above. Codayak then guides you step by step through containment, keeping evidence, scope, notifications and recovery, and keeps a timeline. In Australia, report incidents to the Australian Cyber Security Centre through ReportCyber at cyber.gov.au.

---

## The activity bar

The vertical icon strip on the far left selects what fills the main panel. Chat, Team Mode, Meeting Assistant and Operations sit at the top of the strip; Help and Settings sit at the bottom.

| Icon | Section | Purpose |
|---|---|---|
| 💬 | Chat | The conversation. |
| 🤝 | Team Mode | Peer-to-peer collaboration with other Codayak instances. |
| 🎤 | Meeting Assistant | Live transcript, a curated Insights feed, and an end-of-meeting summary. |
| Clipboard with a checklist | Operations | Codayak's own tasks, scheduled wake-ups, your session rules, progress notes, the worker pool and the repository maps. |
| ❓ | Help | README, user guide and licence rendered inline, with **Save…** and **Print**. |
| ⚙ | Settings | Everything configurable — General, Tools, Testing, LLM Providers, LLM Models, Worker Models, Audio Models, Visual Models, Web Search, Skills, Memory, Trust Engine, DevOps, Code Map, Team Mode and Hot Keys. |

---

## The toolbar

The top toolbar holds the controls for the conversation: the provider list, **Model**, **Max tokens**, **Temp** (or **Effort**, with Low, Medium, High and xHigh, for a model that takes an effort level), **Reset Session**, the context meter and **Worker Models**. The provider cannot be changed while a conversation is under way; use **Reset Session** to switch it. The model can be changed at any time within the same provider, and the conversation carries over. During a Team Mode session the toolbar also shows the Team Mode indicator (see [Team Mode](#team-mode)).

The blue bar beneath it holds the **📁 Working Folder:** picker, **Select Repo** and, once a repository is selected, **Rescan**, **Clear** and **Write to Repo**, followed by the repository path, the active skills (see [Active skills](#active-skills)) and the work-item badge (see [DevOps integration](#devops-integration)).

---

## Chat

### Sending messages

The message box at the bottom shows **"Type your message here…"** as a placeholder until you start typing. Click **Send** (or press **Ctrl+Enter**) to send. While a reply streams, a **Cancel** button appears beside **Send**.

**The assistant keeps to your request.** Its standing guidance keeps it to what you asked, and anything related that it notices — a nearby defect, a risk, a better option — is offered in one line for you to choose, not done unasked.

**Codayak reviews its own change before it hands over.** When **Self-verify** lets the review run, a turn that changes your code ends with a check: Codayak verifies the change, fixes what it finds within the limits you set on **Settings → Trust Engine**, and its closing message says what was checked and what is still open. See [Self-correction](#self-correction).

**Cancel stops everything, mid-flight.** Cancelling doesn't just stop the streamed text — it also stops the tool call currently running, whether that's a repository search, a file read, a network call (web search, DevOps, image generation), a `dotnet` build/test/run (the child process is killed), or a multi-file Coordinator build. Tools that modify files are careful about *where* they stop: a cancelled operation leaves either the original file or a completed write — never a torn, half-written one — and a cancelled directory copy leaves only complete files. The cancelled tool reports itself in the transcript as `[<Tool> cancelled]`.

**Send vs. new line.** The send gesture is configurable in **Settings → Hot Keys** (default **Ctrl+Enter**). A separate **New line in message box** gesture (default **Enter**) inserts a line break without sending. The two work together: if you reassign *Send message* to a bare **Enter**, set *New line in message box* to **Shift+Enter** to add a new line while composing. The input box honours both gestures directly, so Enter-to-send behaves correctly even though the box accepts multi-line text.

### Attaching files to your message

The attach buttons next to the input area let you add:
- **Files** — any file. Codayak sends each file in the form the selected model accepts, and converts it on this computer when the model cannot take it.
- **Directories** — recursively scans for readable files (up to 10 MB each), skipping build and dependency folders such as `bin`, `obj`, `packages`, `node_modules` and `.git`, and binary files.

**How each kind of file reaches the model.** A model takes a file as it is only when its entry in Settings → LLM Models says it can. A model that is not listed there is treated as text-only, so a file it is not confirmed to accept is converted. A converted delivery starts with one line telling the model it is a conversion and what was left out, and the status line names what was converted. A file that cannot be converted is never dropped: the model and you both get a note that names the file and says why. Nothing leaves your computer during conversion.

| Kind of file | Sent as it is when | Otherwise | Not carried by a conversion |
|---|---|---|---|
| Picture | The model can see pictures | Text read from the picture on this computer; a picture in a format the model cannot take is converted to PNG first | the picture itself |
| PDF | The model reads PDF files | Text from the PDF; a scan is shown to a model that can see pictures as page images, and to one that cannot as text read from its pages; a password-protected PDF gets a plain message | pictures, page layout and the structure of tables |
| Word document | No model takes it as it is | Text with headings, lists and tables as Markdown | pictures, comments, tracked changes and page layout |
| Excel workbook | No model takes it as it is | Each sheet as a Markdown table, with formulas shown next to their values | charts, pictures, cell colours and formatting |
| PowerPoint presentation | No model takes it as it is | The text of each slide and its speaker notes | pictures, charts, animations and slide layout |
| Rich Text document | No model takes it as it is | The text, not the markup | pictures, fonts, colours and page layout |
| OpenDocument file | No model takes it as it is | The text, with table rows as rows of cells | pictures, charts, formatting and page layout |
| Web page | No model takes it as it is | The text a reader sees | scripts, styles, links, images and page layout |
| Email message | No model takes it as it is | The headers, the text of the message and a list of its attachments | formatting, pictures and the contents of attachments |
| Jupyter notebook | No model takes it as it is | The cells and their text output | pictures, charts and other rich output |
| Text and source code | Every model | Not applicable | nothing |
| Archive | No model takes it as it is | A list of what it contains | the contents of the files inside |
| Sound recording | No model takes it as it is | A note that names the file | the sound |
| Video | The model takes video | A note that names the file, and the AnalyseVideo tool when it is available | the picture and the sound |
| Other binary file | No model takes it as it is | A note that names the file, its type and its size | the contents |

**Text from pictures and scans.** When a picture or the pages of a scan go to a model that cannot see pictures, Codayak reads their text on this computer with optical character recognition (OCR) and sends it with a line saying it was read from a picture and may contain errors. English is installed with the app. To read another language, put its language file in the `tessdata` folder next to the app and name it, joined with a plus sign, in **Languages for reading text from pictures** (for example `eng+deu`); a language that is not installed is reported by name. Limits you control under **Settings → Tools → Advanced**: **Largest picture read for text megapixels** (25), **Picture text time limit seconds** (60), **Text read per picture or scan characters** (20,000), **Scanned pages read for text** (10) and **Scan reading resolution dpi** (300, from 150 to 600: the detail a scanned PDF is drawn at before its text is read, which is higher than the detail used for page images because small print and figures are misread at the lower one; a page that would pass the largest picture read is drawn at the largest detail that fits, and the message says so). When a limit is reached the message says what was left out and which setting raises it.

**Limits for converted documents** in the same section: **Attached document read limit characters** (400,000), **Rows read per sheet** (2,000), **Sheets read per workbook** (50), **Archive entries listed** (500) and **Largest attached file converted MB** (50). A file over the largest size is attached as a note and is not opened. A scanned document is read page by page within **Scanned document time limit seconds** (300); pages not read by then are left out and the message says how many. A damaged Office file is reported as damaged, and a page that cannot be read is named by its number.

**Converted copies.** Scaled and converted pictures, pasted pictures and the pages of scanned PDFs are kept as temporary files outside your repository, one copy for each distinct file and setting. A copy is removed when no message the chat still shows uses it any more, when you reset the conversation and when Codayak closes; a picture the chat still shows is kept however old it is or however much disk space is used, and copies left by a crash are removed at the next start once they are older than the keep time. Each running Codayak keeps its own copies, so resetting, compacting or closing one never removes another's. **Converted copies disk space MB** (512) and **Converted copies keep hours** (24) bound each Codayak's copies; the copies used least recently go first.

**Team Mode.** Files are not sent to a team member. When your message carried attachments, a task delegated from it says which files they were and that their contents were not sent.

**Drag-and-drop and paste.** You can also **drag files onto the message box** to attach them, and **paste** content directly: pasting an image from the clipboard (a screenshot or copied picture) saves it as a PNG and attaches it as a file, and pasting copied files from Explorer attaches them too. Ordinary text paste is unaffected.

**File dialogs open where you last used them.** Each Open/Save dialog remembers its own folder — attach file, attach directory, save conversation, export memories and so on — and opens there again when that folder is inside the connected repository; otherwise it opens at the repository root. With no repository connected it opens at the remembered folder if it still exists. **Select Repo** is the one exception: it opens at the *parent* of the current repository so a sibling repo is one click away.

**Working with Office documents.** Codayak writes Word, Excel and PDF files. The six document tools (CreateWordDocument, EditWordDocument, CreateExcelDocument, EditExcelDocument, CreatePdfDocument and EditPdfDocument) are switched on and off together by **Office Documents** in Settings → Tools, and Team Mode lists the family as *Office documents* among a peer's enabled tools.

**Word documents.** Attach one or more `.docx` files and ask Codayak to summarise, revise, or combine them — it reads each document's text, and (via CreateWordDocument) can produce a new `.docx` that revises a single doc or merges several into one. You can also attach a `.dotx`/`.docx` template and ask Codayak to base the new document on it, so the output inherits the template's styles, headers/footers, and page layout. Note that attachment reading is **text-only**: the source documents' tables, images, and rich formatting are not carried into the merged output unless you supply a template for the look.

**Editing a Word document.** `EditWordDocument` changes an existing `.docx` in place instead of rebuilding it, so its layout, styles, table of contents, headers and footers stay as they are. One `operation` per call: `replaceText` (body, tables, headers and footers; the result says how many), `replaceSection` (everything under a heading), `insertAfter` and `insertBefore` (beside a heading or a paragraph), `appendContent`, `deleteSection`, `setTableCells`, `updateTableOfContents` and `setInfo`. Added text is Markdown and takes the document's own Heading, list and table styles. Word refreshes the table of contents when you open the document. `.doc` files and password-protected documents are refused.

**Files are never replaced by surprise.** Every tool that writes a file leaves an existing file alone unless the call says `overwrite=true`. A replaced file is backed up first, in the repository's `.coda/backups` folder or in the session output folder, and the result names the backup. If the backup cannot be made, nothing is written.

**Word text colour.** Ask for coloured text and CreateWordDocument writes it, for example `{color:red}**overdue**{/color}`; colours are `#RRGGBB` or a name such as red, green, blue, orange, yellow, grey.

**Word fill.** `{highlight:yellow}text{/highlight}` puts a background behind text, `{shade:#DDEBF7}` at the start of a line fills the paragraph, and in a table `{shade:blue}| Name | Qty |` fills a row while `| {shade:yellow}Late | 3 |` fills one cell.

**Word shapes.** A line such as `{shape:rounded-rectangle fill=blue line=#1F3864 width=8cm height=3cm text="Revenue"}` draws a rectangle, rounded-rectangle, ellipse, line or arrow with its fill, outline, size and text; a name or colour Codayak does not know is reported in the result.

**Word pictures and screenshots.** A line `![The Settings page](path)` places a picture, scaled to the page width, with the text in brackets as a caption under it and as its alternative text for screen readers. The path can be a screenshot Codayak took (its *Saved:* path), a path inside the repository or an attached file, so Codayak can capture each screen of your app and build a user manual or technical document from them. A picture that cannot be found or read is named in the result and leaves *[Image not shown: …]* in the document; a path outside the folders Codayak may read is refused.

**Excel documents.** Ask for a spreadsheet and Codayak writes a formatted `.xlsx` with CreateExcelDocument. The workbook is described as JSON — one entry per sheet:

```json
{ "sheets": [ { "name": "Sales",
  "columns": [ {"header":"Region","width":18}, {"header":"Revenue","width":14,"format":"currency"}, {"header":"Date","format":"date"} ],
  "rows": [ ["North", 1234.5, "2026-10-24"], ["South", 980, "2026-10-25"] ],
  "freezeHeader": true, "autoFilter": true, "totals": {"Revenue":"sum"} } ] }
```

The same sheets can be written as Markdown instead: each `## Heading` followed by a pipe table becomes one sheet named from the heading, with numbers, percentages, dollar amounts and ISO dates typed automatically. Formatting applied to every workbook:

- **Header row** — bold on a light fill. **Freeze header** and **filter buttons** are on unless the request switches them off (`freezeHeader`, `autoFilter`).
- **Typed cells** — numbers are stored as numbers, ISO dates (`2026-10-24`, `2026-10-24T13:30`) as real dates, `true`/`false` as booleans. A `text` column keeps digits as text, so postcodes and identifiers keep their leading zeros.
- **Column formats** — `general`, `integer` (`#,##0`), `decimal2` (`#,##0.00`), `currency` (`$#,##0.00`), `percent` (`0.00%`, so `0.25` shows `25.00%`), `date` (`yyyy-mm-dd`), `datetime` (`yyyy-mm-dd hh:mm`) and `text`.
- **Column widths** — the width named in the request, or sized from the content up to **Excel column width limit characters** (60 by default). A width that is named is never capped.
- **Totals row** — `sum`, `avg`, `count`, `min` or `max` per column, written as live Excel formulas under the data and left out of the filter.
- **Sheet names** — at most 31 characters, none of `[ ] : * ? / \`; a name that had to change is reported in the result.

**Formulas.** A cell whose text starts with `=` is written as a live Excel formula, for example `"=SUM(B2:B9)"`. Excel calculates it when the file opens, so no stored result is written. To keep a literal that starts with `=`, write the cell as `{"text":"=not a formula"}`. A formula that is empty or has unbalanced brackets or quotation marks is written as text and the result names its sheet, cell and the reason. A table cell in the Markdown form that starts with `=` is a formula too.

**Cell, column and row styling.** A cell can be an object: `{"value":1234.5,"format":"currency","fill":"#FFF2CC","color":"#9C0006","bold":true,"italic":true,"underline":true,"align":"right","wrap":true,"border":true,"comment":"note","link":"https://example.com"}` with one of `value`, `formula` or `text`. Colours are `#RRGGBB` or a name (black, white, red, green, blue, grey, orange, yellow), the same names the PDF stamps use. The same style keys work on a column (every data cell in it), in a sheet's `headerStyle` (over the default bold, filled header) and `totalsStyle`. A row can be `{"cells":[...],"height":24,"fill":"#DDEBF7"}`; its fill applies to cells that set no fill of their own. Links must be `http`, `https` or `mailto` addresses. Identical looks share one cell format, so the file does not grow with the number of cells.

**Conditional formatting, merges and sheet options.** `"conditionalFormats":[{"range":"B2:B100","rule":"lessThan","value":0,"fill":"#FFC7CE","color":"#9C0006"}]` accepts the rules `greaterThan`, `lessThan`, `between` (with `value2`), `equal`, `notEqual`, `containsText` (with `text`), `duplicate`, `top10`, `bottom10`, `colorScale` (optional `minColor` and `maxColor`) and `dataBar`. A rule with no look given marks cells with a light red fill and dark red text. `"merges":["A1:D1"]` merges ranges. Sheet options are `hideGridlines`, `tabColor`, `zoom` (10 to 400), `printTitleRows` (rows that repeat on every printed page) and `freezePanes` (a cell such as `B2`; `freezeHeader` still works). Charts, pivot tables and macros are not supported.

Attach an `.xlsx` or `.xltx` template and Codayak writes the sheets into a copy of it: a sheet with the same name is replaced, any other is added, and the template's styles and other sheets are kept. A file that is not a workbook is refused with a plain message. Row and sheet counts are limits you control under **Settings → Tools → Advanced** — **Excel rows per sheet** (100,000), **Excel sheets per workbook** (50), **Excel column width limit characters** (60), **Excel conditional formats per sheet** (200), **Excel merged ranges per sheet** (500) and **Excel styles per workbook** (4,000). When a limit is reached the result says what was left out and how to get the rest. An existing workbook of the same name is backed up first when Write to Repo is on.

**Editing Excel workbooks.** `EditExcelDocument` changes an existing `.xlsx` — including one Codayak just wrote — with one `operation` and a JSON `content` holding its parameters:

| Operation | What it does |
|---|---|
| `setCells` | Writes values, formulas and styles into cells (`{"sheet":"Sales","cells":{"B12":{"formula":"SUM(B2:B11)","bold":true}}}`); cells that are not named keep their content and look, and a named cell keeps its look except for the style keys given |
| `appendRows` | Adds rows below the last used row, in the same cell shapes as a new workbook |
| `addSheet` | Adds a sheet from the same sheet description a new workbook uses; formulas can refer to other sheets by name, and an optional `cells` map (`{"A1":{"formula":"Sales!D5","bold":true}}`) writes free-form cells in the same edit, so a sheet may have no columns at all |
| `deleteSheet` / `renameSheet` | Removes or renames a sheet; formulas and names that referred to it are rewritten, or become `#REF!` for a deleted sheet, and the result says how many |
| `setColumnWidths` | Sets the width of named columns (`{"widths":{"A":18,"B":12}}`) |
| `addConditionalFormat` | Adds the rules described above to an existing sheet |
| `merge` / `unmerge` | Merges or splits ranges |
| `clearRange` | Empties a range: values only (keeping styles) or values and styles |
| `setInfo` | Sets the workbook's title, author and subject |

The workbook is found the same way the PDF tools find a PDF: a repository path, `[Name] path` for a reference folder, an attached file name, or a file Codayak wrote earlier in the session. The result is written beside it as `name-edited.xlsx` (or the `output` name) and never replaces the original unless you agree (`overwrite`), in which case the original is backed up first; a result written to a new file ends by saying the original is unchanged. `.xls` files and password-protected workbooks are refused with a plain message, and an operation that names a sheet that does not exist lists the sheets that do. Formulas are shown as `=FORMULA` when Codayak reads a workbook back and they have no stored result.

#### PDF documents

PDFs work in three ways: Codayak can **read** them (including scans), **create** them, and **edit** existing ones.

**Reading scanned PDFs.** A PDF with a text layer is read as text. A scan has pages but no text, so Codayak draws its pages: a model that can see pictures gets them as images, and a model that cannot gets the text read from them.

- **Attached to a message.** When the model can see images, each page of a scanned PDF is attached as an image, exactly like a pasted screenshot, and the message carries the note *scanned PDF — N pages shown as images*. When the model cannot see images, Codayak reads the text of the pages on this computer and sends it; when nothing can be read, the note says the PDF is a scan with no text layer and to switch to a model that can.
- **On request.** `ReadImage` accepts a `.pdf` path and a `pages` value such as `3`, `1-4` or `2,5,9-`, and shows those pages to the model: any page of any PDF, scanned or not. With no `pages` it shows page 1. Files in the session output folders and files you attached or Codayak wrote earlier in the session can be viewed without a repository, and `EditPdfDocument` and `CreatePdfDocument` find them the same way.
- **From `RequestDocuments` and work-item attachments.** A scanned PDF returns a pointer to `ReadImage`; a scanned attachment on an Azure DevOps work item or GitHub issue is shown the same way as an attached one.
- **Limits you control** under **Settings → Tools → Advanced**: **PDF pages shown per request** (20) and **PDF page resolution dpi** (150). When the page limit cuts a request, the result says which pages were left out and how to ask for them. Page images are kept with the other converted copies.

**Creating a PDF.** Ask for a PDF and Codayak writes it with `CreatePdfDocument` from the same Markdown the Word tool reads:

- `#`, `##`, `###` headings; paragraphs with `**bold**`, `*italic*` and `__underline__`;
- bulleted lists (`-` or `*`) and numbered lists (`1.`), indented two spaces per level;
- pipe tables (the first row is the header, repeated on each page the table continues onto);
- images as `![alt](path)`, with the path relative to the repository or the session folder (PNG and JPEG);
- `---` on its own line for a horizontal rule (in Word the same line is a page break) and `\page` for a page break;
- `[TOC]` is ignored, and the result says so.

Options are the page size (**A4** by default, or **Letter**), header and footer text on every page (`{page}` and `{pages}` become the page number and page count), and an optional `.ttf` font to embed. The standard PDF fonts have no glyphs for many accented letters and symbols; those are shown without the accent or as `?`, and the result says how many. Pass a font file (for example `arial.ttf` from the Windows fonts folder) to show them; bold and italic then use the same face. The page count is limited by **PDF pages per document** (500). Title and author are stored in the document information.

**Editing PDFs.** `EditPdfDocument` changes existing PDFs with one `operation`:

| Operation | What it does |
|---|---|
| `merge` | Joins the PDFs in `inputs`, in order |
| `split` | One file per group in `ranges` (`1-3\|4-6\|7-`), or `each` for one file per page |
| `extractPages` | Writes the named pages as a new PDF |
| `deletePages` | Writes the PDF without the named pages |
| `reorderPages` | Writes the pages in the order given; pages not named follow |
| `rotatePages` | Turns pages 90, 180 or 270 degrees clockwise |
| `appendPages` | Adds pages of a second PDF at the end or after a chosen page |
| `stampText` | Prints text (several lines allowed) on chosen pages: a watermark, date or signature block |
| `stampImage` | Places a PNG or JPEG on chosen pages |
| `setInfo` | Sets the title, author and subject |

Pages are written like `3`, `1-4`, `2,5,9-` (to the last page) or `all`. Stamps go at a named position (`topLeft`, `topCenter`, `topRight`, `middleLeft`, `center`, `middleRight`, `bottomLeft`, `bottomCenter`, `bottomRight`) or at `x` and `y` points from the bottom-left corner. A password-protected input opens when you give its `password`; the result is not protected. Results are written to the output folder and **never replace the original** unless you ask for it with `overwrite`, and then the original is backed up first.

**What cannot be done.** Pages are copied whole, so existing text runs, form fields, bookmarks and links are not rewritten in place or carried over. Stamps are drawn on top of the page; stamped text cannot be rotated or made transparent (a lower `opacity` lightens the colour instead). A stamp on a rotated page is placed in the page's own orientation. PDFs are not encrypted on output.

Attachments show as a chip on your message bubble (`📎 name` for one file, `📎 3 files` for several). The full file list is preserved in the transcript even after the active attachment list is cleared for the next message. **Hover the chip** for a popover listing every attached path; attached **images** (PNG, JPG/JPEG, GIF, WEBP, BMP, TIFF, ICO, HEIC/HEIF, AVIF — including pasted screenshots; HEIC and AVIF need the matching Windows codec installed; an image in a format the model cannot take is converted for it, and photos taken sideways are turned upright) show a thumbnail above their path, capped at 240 px on the longest side. Thumbnails are shown for the first six images on a message; an image that has since been deleted or cannot be decoded falls back to its plain path row. The popover stays open while your pointer is over the chip or the popover itself (it hides a moment after you leave both), and when its content is taller than the popover the mouse wheel scrolls the popover's own content — never the transcript underneath. The same hover thumbnail appears on the chip in the input area before you send.

### System prompt

The **System Prompt** section (above the message box) holds context sent on every message:
- Free-text instructions ("You are a senior C# engineer…").
- Attached reference files (always-on context).
- **Reference repositories** — code maps from other repos, shown to the LLM for pattern reference only, always in skeleton form.
- **Reference directories** — any folder you attach with **Attach Directory** becomes a *browsable* read-only root: its files are attached as context AND the read tools (RequestSourceFiles, SearchCodebase, ListDirectory) can reach into it on demand via a `[Name]` path prefix (the folder's leaf name). A large directory is attached as a browsable file listing rather than inlined in full, and the model reads its files on demand. Unlike a reference repo, no source-code map is built — it is a searchable, listable tree. It's never writable; the directory mutation tools only ever touch the working repo.
- **Reference wikis** — Azure DevOps or GitHub wiki page trees (see [Working with a repository](#reference-wikis)).

The system prompt persists across sessions.

### Streaming and tool calls

When the LLM responds, text streams in as it is written. If it calls a tool — native function calling, where the model asks for an action by name — you see a status update ("Patching file…", "Running .NET tests…") and the tool output appears as a separate block. The model then continues with the result in a tool-calling loop that can run up to **Max tool-call rounds** times (default 250, configurable in **Settings → Tools**). Everything the assistant does in one exchange — its prose and every tool block, across every round — stays in **one assistant bubble**, in the order it happened, instead of opening a new bubble for each round. In a very long tool loop Codayak may also insert a context checkpoint, a short round in which the model writes a note to itself, to keep the request inside the model's window; see [Context protection and result limits](#context-protection-and-result-limits). The note is listed on the **Operations** page and is not shown in the chat.

### Browser conveniences in the chat view

The chat transcript is rendered in an embedded browser view, so the standard browser niceties work inside it for free — nothing to enable:

- **Find on page** — **Ctrl+F** opens Chromium's in-page find bar to search the visible conversation (with next/previous and match count). Handy for jumping to a symbol or phrase in a long transcript. The magnifying glass at the top right of the chat opens the same search.
- **Zoom** — **Ctrl++** / **Ctrl+-** to scale the chat text up and down, **Ctrl+0** to reset. (This is the view's own zoom, independent of the **Font size pixels** setting, which sets the baseline.)
- **Select and copy** — click-drag to select any text and **Ctrl+C** to copy; code blocks keep their formatting. Right-click for the transcript menu (see [Copying, scrolling and deleting](#copying-scrolling-and-deleting)).

These act only on the chat transcript pane. The composing box, system-prompt box, and other text fields are ordinary editable controls with the usual Cut/Copy/Paste/Undo (and their own right-click menu).

### Copying, scrolling and deleting

Right-click in the transcript for a short menu:

- **Copy** (Ctrl+C) — copies your selection or, with nothing selected, the message you right-clicked (no role label). Bulleted and numbered lists keep their markers (`- Apple`, `1. Red`) and blank lines when you paste them into the message box or a text editor, and Codayak also puts a formatted copy on the clipboard for programs that accept one. Code you copy from inside a code block keeps its line breaks, indentation and blank lines, however the selection starts and ends.
- **Copy All** — copies every message in the conversation, without role labels.
- **Open File Location**, **Show Diff** and **Open Link** — appear only when the message you right-clicked contains a file link or a web address. **Open File Location** covers every file link, the diff links on tool lines and in the reply included, and opens Explorer at the file with the file selected and the window in front; the status line says so when the file is not found. Each file is listed once however the message names it: `Flex/BadService.cs`, `Flex\BadService.cs` and the full path `C:\…\Flex\BadService.cs` are one entry. **Show Diff** appears with **Open File Location** when the file was changed this session, and opens the side-by-side diff window.
- **File links.** A file in the Files Changed panel is a link wherever a message names it. Clicking the link opens the file with its system default application. A path with spaces in the file name, such as `C:\Repo\Documents\WI15020 Change Notes.docx`, links as one path when the whole path is in the panel; part of a path is never linked and the words after it stay plain. A file name on its own, such as `BadService.cs`, links to the full path when exactly one file with that name is in the panel; with two files of that name, or none, it stays plain. When a file joins the panel, earlier messages that named it become links at once, without redrawing the chat or moving the view, and a file removed from the panel stops being a link the same way. A `file:///` address, such as `file:///C:/My%20Folder/page.html` or `file://server/share/page.html`, is read as the path it names and links by the same rules as that path, in the reply text, in a code span, in a tool line and in a `[text](file:///…)` link.
- **Delete Turn** — removes the right-clicked prompt and everything it produced, after you confirm in a dialog titled *Delete Turn* (*Delete this turn from the conversation? Your message and every reply to it are removed, including from the saved conversation.*, with **Delete** and **Cancel**). It also copes with a bubble that has no matching history entry (it removes just the bubble).

**Scroll to latest message.** When you scroll up away from the newest content, a ▼ button appears at the bottom-right of the transcript (tooltip *Scroll to bottom (End)*). New content never pulls the view away from what you are reading — a small dot on the button tells you something has arrived. Click the button, or press **End**, to jump back and resume following.

**A declined or failed send leaves nothing behind.** If you choose **Cancel** on the *Context Window Almost Full* warning (it appears only when Codayak cannot reduce your request enough to fit the model's context window, and never when it can shrink the request itself, for example by trimming an old conversation after a long pause or compacting older exchanges; it shows how full the window will be, then asks *Codayak cannot reduce this request enough to fit the model's context window, so sending may fail. Send anyway?*, with **Send** and **Cancel** and no default button), or a send fails before any reply arrives, your message bubble is removed from the transcript, your typed text and attachment chips go back into the message box, and the conversation history is rolled back — so the next send never includes the abandoned message and Delete Turn keeps working. After a failed send only an error bubble remains, and it is worded for people rather than machines, for example `[Error: Request rejected by Anthropic (HTTP 400): max_tokens: 9999999 > 128000, which is the maximum allowed number of output tokens for claude-sonnet-5-5]` — the status and the provider's own message; the request id and the raw response go to the log only (see [Log file location](#log-file-location)). The context meter returns to its figure from before the failed send. When a turn ends with no reply after a tool call, the chat says so — *The model returned no reply after the last tool call. Send again to continue.* — instead of leaving an empty bubble.

### Resetting the session

The **Reset Session** button opens a dialog with independent choices:
- **System prompt** — clear text and/or attached files.
- **Auto-save** — **Turn off Auto-save** stops auto-saving as part of the reset; the conversation saved so far stays on disk. It can always be ticked; when Auto-save is already off, ticking it changes nothing.
- **Conversation** — keep all / prune older than N exchanges / **remove the most recent N exchanges** / clear everything. When you keep any of the conversation, the chat is drawn again with each of your messages as you typed it and each message showing the time it was sent. Every mode clears the active skills, and the skills line on the Working Folder bar updates at once.
- **Your choices are remembered** — the tick boxes keep their state from one reset to the next for the rest of the session, and return to their defaults when Codayak restarts. Cancel leaves them as they were.

This lets you pivot mid-task without losing your persona or repo context.

> **Recovering a stuck session:** try the simplest fixes first. If a response stalls or comes back empty, ask Codayak to **continue** — a transient stall usually resumes cleanly. If the same model keeps stalling on the same conversation, **switch models in the toolbar and try again** (the conversation carries over); some stalls are specific to one model, and a different model — or the same one after a turn or two — often continues without issue. Only then reach for the surgical options: if a turn ends with a tool returning an enormous result, the next request can exceed the context window and fail *every* time — and "prune older than N" can't help because the offending turn is the newest one. Use **Remove the most recent N exchanges** to drop the poisoned tail while keeping your earlier work — or, more surgically, **right-click any of your messages in the transcript and choose Delete Turn**: it removes just that prompt and everything it produced (including an oversized tool result or image), even from the middle of the session. (Codayak also caps any single tool result stored in history, so this is rare — but the escape hatches are there.)

### Context meter

The **context meter** in the top toolbar shows the input tokens used against the model's context window (the most tokens it can take in one request), broken down into Sys / Tools / Chat / Out. When a request is too large for the window and Codayak cannot shrink it enough itself, it warns before sending. Only requests that were answered count: a send that fails with no reply restores the previous figure. Separately, before *every* provider call Codayak measures the real outgoing request against the model's window and shrinks it or refuses it rather than let it overflow — see [Context protection and result limits](#context-protection-and-result-limits).

Hover over the meter for a second line showing how much of your input was served from the provider's prompt cache, for the last exchange and for the whole session, with the session's input split into the shares read from the cache, written to it and sent fresh. It reads *not reported by this provider* where a provider does not report caching, and starts again on Reset Session and Restore Session.

### Prompt caching and cost

Prompt caching means the provider keeps the repeated start of a request and bills it at a lower rate. Codayak works to serve as much of every request as it can from the provider's own prompt cache, which matters most in a long, tool-heavy conversation.

- **Anthropic** — Codayak places the cache breakpoints itself. The stable system prompt and tool definitions (often ~100,000 tokens) are requested with the **1-hour** cache lifetime (time to live, TTL) instead of 5 minutes, so a coffee break, a meeting, or a Team Mode delegation that runs long doesn't throw the whole prefix away and force a rebuild at the full rate; the rolling conversation history is marked separately and refreshed each round.
- **The very end of the conversation is self-optimising.** Whether that tail also gets the 1-hour lifetime is decided by an adaptive policy, once per exchange, from your session's own rhythm rather than a fixed rule. Codayak starts from a default, checks whether each choice paid off once the next request lands, and moves towards whichever lifetime your actual pace calls for — quick back-and-forth turns settle on the 5-minute lifetime, while a pending delegation, a turn that's waiting on you, or long gaps between exchanges push it towards the 1-hour lifetime. What it has learned is saved between sessions (see Resume trim under [Advanced limits](#advanced-limits)). Codayak requests a lifetime; it cannot make the provider keep a cache that long, and the hit rate in the context meter tooltip shows what was actually read from it.
- **The code map stays pinned while the cache is warm.** A file change no longer forces a long conversation to be sent in full again: the map in the prompt is kept unchanged while the conversation's cache is warm, and what changed in the repository reaches the assistant as a compact update with your next message. See [The source-code map](#the-source-code-map).
- **Task-list and skill changes travel as a note.** While the cache is warm, a change to the task list or to the active skills reaches the assistant as a short note with your next message instead of rewriting the saved block. The block is written again once the cache has lapsed, or after Reset Session or Restore Session.
- **Far fewer cache rewrites.** Pruning older exchanges and reclaiming used tool results are batched into fewer, larger steps, and a conversation's Anthropic cache lifetime is not changed part-way through, so a long conversation keeps reading from the cache instead of paying to rebuild it.
- **A long pause no longer lets the cache lapse.** When a conversation is on the 5-minute lifetime and a pause is about to outlast it — a long build, test or UI run, or a wait on you — Codayak sends a cache keep-alive: the same request again with a one-token reply, just before the five minutes end. That is one cache read instead of writing the conversation again, and it shows nothing in the chat, the transcript or the context meter; its read still counts in the meter tooltip's session hit rate. At most **Keep-alive pings** (default 2, range 0 to 12; 0 turns it off) are sent per pause, only for a conversation of at least **Keep-alive minimum history tokens** (default 20,000, range 0 to 1,000,000; a smaller one is written again instead), both under **Settings → Tools → Advanced**. The 1-hour lifetime, the Economy profile and providers that do not report caching send none; a failed ping is logged once and ends the keep-alive for that pause.
- **Images stay put.** Screenshots and other images produced by tools are cleared by the context clean-up, together with the tool results around them, and the note left in their place names the saved file so the assistant can load it again; pictures you attach are not treated as tool results. A request drops images only at the provider's own count limit or at the image size ceiling of 20 MB: the oldest are replaced by a short note in one batch that leaves half the limit free, and an image that has been replaced stays replaced. **Images per request** (default 0, the provider's limit; range 0 to 3,600) sets a lower limit of your own. When a request to Claude carries more than 20 images, a picture longer than 2,000 pixels on a side is scaled down. The images attached to your latest message are kept unless they alone exceed the size ceiling, in which case the largest of them are replaced.
- **Other providers cache automatically.** OpenAI, xAI, Google, Moonshot, MiniMax and Zhipu manage their own prompt caching server-side; Codayak reads back whatever they report as cached and folds it into the same accounting, so the saving is visible regardless of provider. For OpenAI and xAI, Codayak also sends a cache routing key — a short code made from the conversation, with none of its text in it — so the conversation returns to the server that already holds its prompt cache; **Send a conversation routing code** (default on) is under **Settings → Tools → Advanced**. Requests sent only once, and self-hosted endpoints, never carry it. Moonshot's cache writes are counted in the same figures.
- **Less-used tools load only when needed.** On Anthropic models that support tool search, deferred tool loading means the tools for creating and reviewing DevOps items, wikis, browser and desktop testing, Office and PDF files, images and video, committing to Git, folder operations, backup and restore, project scaffolding, the Coordinator, the research panel, diagrams, web search, test accounts and databases, finding decisions, MCP servers and skill authoring are found through Anthropic's own tool search instead of being sent with every request. The tools for reading, searching, changing, building and testing code, running SQL, reading Git status, differences, history and branches, deleting, moving and copying files, Azure DevOps work items and pull requests (read, search, comment and update), the task list, skills, verification, documents and help, large-result access, worker offload, peers and Learning Memory are always sent. **Load less-used tools on demand** (default on) is under **Settings → Tools → Advanced**, and a change takes effect in the next conversation or when the prompt cache has lapsed. A conversation that attaches or names an Excel, Word or PDF file gets the Office tools loaded from the next point the cache has lapsed, and every search the model makes for a tool is written to the log. The context meter counts only the tools that are loaded, and Codayak's log records the split once per session with a line that starts `Tool deferral on`. GitHub issues and pull requests are among the tools loaded on demand. Every other hosted provider and model receives every tool; a self-hosted model switches to a compact tool set when the full one would crowd its window (see [Compact prompt for self-hosted models](#compact-prompt-for-self-hosted-models)).
- **Resumed conversations and large results.** A conversation resumed after a long pause is trimmed once before its first message, and a large tool result can be replaced by a short digest written by a worker; both are described under [Advanced limits](#advanced-limits).
- **See it for yourself.** Every completed exchange writes one line to Codayak's own log — `Prompt cache: rounds=N, freshIn=…, cacheRead=…, cacheWrite=…, hitRate=…%` — to `%LOCALAPPDATA%\Coda\logs\app.log` (see [Log file location](#log-file-location)). Nothing here needs configuring; it all runs automatically.

### Saving and printing

The **💾 Save** button (or **Ctrl+S**) saves the conversation (Markdown, plain text, or HTML). The **🖨 Print** button (or **Ctrl+P**) prints via the native Windows pipeline.

### Auto-save

Tick the **Auto-save** checkbox (next to 💾 Save) to have Codayak re-save the full conversation as Markdown after every assistant response. Ticking it opens a folder picker; the session then writes to one timestamped `coda-conversation-YYYYMMDD-HHMMSS.md` file in that folder, overwriting it on each save so the file always holds the complete transcript. Auto-save is deliberately **session-only** — it is never restored on startup, and turning it off never deletes anything. The chosen destination shows below the user files list while active.

### Restore Session

Auto-saved (or manually saved) conversations can be brought back into a new session without flooding the context window with raw transcripts. Click **🕘 Restore Session** (below the user files list):

1. A file dialog opens — on the auto-save directory when auto-save is on, otherwise on the folder you last restored from. Multi-select the `coda-conversation-*.md` files to include. If the session is already open in another Codayak window, the *Session Already Open* question says so before anything changes: **Cancel** goes back, and **Restore Anyway** opens it here too.
2. If a summary already exists for that folder, the *Restore Session* question reads *An existing session summary was found. Update it with the new conversations only, or rebuild it from all selected conversations?* Choose **Update** to add only the conversations not already covered, **Rebuild** to start from scratch (the escape hatch if the summary has drifted or been hand-edited badly), or **Cancel** to stop. Neither answer is the default, so Enter never starts either.
3. Codayak distils the selected conversations with a **worker** into a compact session summary — current state, decisions with their rationale, open questions, and key facts. Tool payloads, file dumps, and oversized code blocks are stripped mechanically before the LLM sees anything, so distillation is fast. A wait cursor and status-bar progress show it working.
4. The result is written to `coda-session-summary.md` beside the transcripts and attached to the **system prompt** as a 🕘 chip, so it is included on every send. It is small, and you can remove it like any other chip.
5. The newest exchanges of the conversation come back in full as the conversation itself, so the model continues from your own words and its own replies. Codayak takes whole exchanges, newest first and across every transcript you selected (newest transcript first), until the whole context window would pass **Window after restore percent** (default 33; set it under **Settings → Tools → Advanced**, 0 to 80). The figure is the total, the one the context meter shows: the system prompt, the tools and the session summary count towards it, and Codayak checks the result against the provider's own token count where the provider offers one. An exchange found in more than one transcript comes back once, in its whole form. Everything older is covered by the session summary, which also covers the restored exchanges. One line above them says how many exchanges came back and from which files, for example `🕓 Restored the last 12 exchanges in full from coda-conversation-20261222-091500.md. Earlier exchanges are in the session summary.` They are drawn as normal chat bubbles: Previous message and Next message step through them, Delete Turn and Reset Session remove them like any other message, and saving the conversation writes each of them once.

**What comes back in full.** Each restored exchange is your message — your own text after a compact `Sent <date> (UTC offset)` line, without the material Codayak composed into it — and the assistant's reply, with its prose and code blocks complete. Each tool result in the reply is a one-line note such as `[Tool result: === BUILD RESULT: SUCCESS ===]`. Codayak's own turns (image reviews, reflection requests, wake-ups) and its `[Acknowledged]` gap-filler are left out, and so is an exchange that never got a reply. An exchange is never cut: the newest one comes back whole even when it takes the window past the figure, and the status line says so. Because exchanges are whole, very long ones can leave the window well below the figure. When the model's window cannot hold even the newest exchange beside your next message, none comes back and the status line says so. The first message after a restore carries the restored exchanges as they are. With the figure at 0, only the session summary is restored. Restoring the same conversation again does not add its exchanges a second time.

**Permissions are asked again.** A restore starts a fresh session, so consent you gave earlier is cleared: database access you approved, external browser origins, registered `/secret` credentials, and the on-demand read permission for oversized attached files. Codayak asks again the next time it needs them. **Write to Repo** is a switch, not an approval, and stays as you set it. The same clearing happens on **Reset**.

**The work-item badge returns.** If the saved conversation was working on an Azure DevOps work item, the **WI…** badge in the toolbar and window title is re-applied after the restore (see [Work-item badge](#devops-integration)). Transcripts saved before 1.8.0 carry no badge information.

Day over day, click Restore Session again and select all the conversations including today's new one: already-covered files are skipped and only the new conversation is folded into the existing summary, preserving earlier decisions verbatim. The summary file is plain Markdown — open and hand-edit it if the distillation got something wrong (the next incremental update builds on your edits). The original transcripts are never modified or deleted.

---

## Working with a repository

### Selecting a repo

Blue bar → **Select Repo**. Codayak scans the directory tree (respecting `.codaignore`), builds a source-code map of every project and type, and injects that map into the system prompt on every send.

### The Working Folder indicator

The blue bar opens with a **📁 Working Folder:** caption. It always shows where Codayak is working: when a repository is selected, that's the repo root (with project/file counts — build output such as `bin`/`obj` and, in a git repository, git-ignored files are not counted); when no repository is selected, it's the folder where generated files (documents, diagrams, images) are written — `MyDocuments/Codayak/Documents` — so you can always see where output will land.

### Recent repositories

The **📁 Working Folder:** caption doubles as the recent-repos picker — it shows a ▾ chevron and a hand cursor. **Click it** to drop down the last six core repositories you've connected, newest first, and pick one to reconnect without browsing for the folder. The list persists across restarts (stored in settings) and de-duplicates, so reselecting a repo moves it to the top rather than adding a duplicate. A remembered repo whose folder has since been moved or deleted is reported and pruned from the list. Only the active/core repo is tracked here — reference repos are not. (Before you've connected any repo, clicking the caption notes that there is no history yet — use **Select Repo** to choose your first.)

### Write to Repo

The **Write to Repo** toggle (blue bar) controls whether the LLM can modify files. Ticking it asks first, in a dialog titled *Enable Write to Repo* (*Write to Repo lets Codayak change files in this repository. Every file is backed up first. Turn it on?*, with **Turn On** and **Cancel**). When **off**, write-bearing tools (PatchFile, DeleteFile, MoveFile, RestoreBackup, dotnet scaffolding) aren't even advertised to the LLM. When **on**, they become available — and every write is preceded by an automatic backup to `.coda/backups/`.

### The source-code map

The source-code map is a Roslyn syntax-tree index of your C# projects, files, every public and internal type and every member, with a dependency graph built from inheritance, constructor injection and references inside method bodies, so the LLM navigates by signature instead of reading every file. The map is built from C# files.

**Tiered detail:**
- Small repos → full map (every member of every type).
- Large repos → automatic skeleton (types and namespaces only). The LLM calls `LoadTypeDetails(typeName)` when it needs full member signatures for a specific type. The switch is decided once per repo load against the **baseline** of every send — the system prompt (persona, maps, memories) plus the tool schemas, *not* the conversation: when that baseline would exceed the **Skeleton threshold percent** share of the model's context window (default 25%), the map degrades. Configurable in **Settings → Code Map → Source Code Map**.
- Reference repos → always skeleton.

**The map stays stable while a conversation is warm.** The map in the prompt is kept unchanged for as long as the conversation's cache is warm, so a long conversation is not re-sent in full after every file change. Changes arrive as a compact update with your next message, and the map is written again in full only when the cache has already lapsed and the updates pass a quarter of the map's length, when the repository or detail level changes, or when the updates reach two and a half times the map's length (**Warm re-write threshold percent** under **Settings → Tools → Advanced**, default 250). The **Operations** page always shows the live map.

**The map is cached.** Codayak saves each repository's map under `{repo}/.coda/map-cache/` and reuses it the next time the same tree is loaded — including by a second Codayak instance. The cache is keyed on the folder, its file count and its newest modification time, so a file added, removed or edited makes Codayak rescan automatically (the log says `Code map cache stale — rescanning`). Delete the folder at any time; it is rebuilt.

**The map is checked before every request.** Codayak compares the repository with its map before the first request of every exchange and before every delegated task starts, so a file another Codayak, your editor or git just changed is already known when the model looks for it. When something changed, the status bar and a peer's activity feed show "Repository map updated: N projects, M files." and the model receives the changes with that request. A refresh reads only the files that were added or changed.

### Reference wikis

Click **📖 Add Ref Wiki** in the system prompt area to add an Azure DevOps or GitHub wiki as read-only reference context. The wiki's page tree (titles, paths, sections) is enumerated once — via the platform's REST API for Azure DevOps, or via a git clone of the wiki repository for GitHub (see [GitHub wiki behaviour](#github-wiki-behaviour)) — cached to disk, and injected into the system prompt — so the LLM knows what pages exist and can call `ADO_SearchWiki` / `ADO_GetWikiPage` or `GH_SearchWiki` / `GH_GetWikiPage` with accurate paths.

- If exactly one DevOps connection is configured, it's used automatically; if several are (across either platform), a picker lists them as `Platform — Connection name` so you choose which one's wiki to add.
- **Wiki tool calls follow the wiki's connection.** Each reference wiki remembers which connection it was loaded from. When exactly one wiki of a platform is attached, the wiki tools (`ADO_SearchWiki` / `ADO_GetWikiPage` and the `GH_` equivalents) automatically use that connection — even when a different connection is active in this window. With several attached, the injected wiki map names each wiki's connection (`Connection: … — pass this name as the 'connection' argument to the wiki tools.`) so the model can address the right one; an explicit `connection` argument always wins.
- First load enumerates via the platform API; later sessions load instantly from the disk cache.
- The wiki appears in the system-prompt files list; remove it with the × button.
- If a wiki fails to load, an error dialog reports which wiki failed and why, the status bar shows a one-line summary of the reason, and nothing is added to the list.
- When combined reference content (code map + reference repos + wikis) exceeds the skeleton threshold, wiki maps degrade to a "search-only" view of the 25 most-recently-edited pages.
- Wiki references aren't persisted across restarts (re-adding is instant thanks to the cache). To refresh after pages change, remove and re-add.

**Requirements:** Azure DevOps needs Organisation, Project, and PAT set on a connection in Settings → DevOps; GitHub needs Repository (`owner/repo`) and PAT. Every fully-configured connection is offered in the picker — not just the active one.

### `.codaignore`

A file at the repo root, identical in syntax to `.gitignore`. Anything matched is excluded from source-map scanning and codebase searches. Codayak auto-adds generated artefacts (Mermaid HTML, Word docs, images) so they don't pollute future scans.

In a **git repository**, files that `.gitignore` excludes (including nested `.gitignore` files and your global ignore file — Codayak asks git itself, once per scan) are also left out of the source-code map, codebase search and the file count. If `git` is not installed, the folder is not a git work tree, or the check takes longer than 15 seconds, only `.codaignore` and the built-in vendored-folder list apply.

### Diff view

When a tool modifies an existing file, open the diff from the **Files Changed** panel (**Show Diff**) or by right-clicking the file name in the chat and choosing **Show Diff**. Either opens a dedicated **side-by-side diff window** (backups under `.coda/backups/` are the "before"). Brand-new files have no prior version to compare, so the panel shows **New File** for them, which opens the file. When a verification writes a report, the panel lists it too, with a **Report** button that opens it; the latest few reports stay listed (**Report rows in Files Changed** under **Settings → Tools → Advanced**, default 3, 0 lists none) and an older one leaves the list while its file stays on disk. A reply that names a listed report, as a code span, a path or a bare file name, links to it.

File-path links on write-bearing tool-activity lines (including the `Trust verdict: … — report: …` line) open the file with its system default application when clicked, as every file link in the chat does. Right-click the link to a file that was **modified** this session (a backup exists) and choose **Show Diff** to see what changed; a **newly created** file — a verification report, a `Document created` / `Wrote` / `Saved` target, a copy or move destination — has no earlier version, so its menu has no **Show Diff**. Links are recognised on `Patching file:`, `=== PATCH RESULT:`, `Writing to repo:`, `Document created:`, `Created:`, `Copying file:` and `Restoring backup:` lines, and the whole path is linked even when a folder in it contains spaces (for example `QA Testing/Defect_Log.md`). Files listed in the Files Changed panel are links wherever the chat names them — on every activity line, read lines such as `Reading section of:` and the `═══ path — lines …` header included, on the line that reports them (Word, Excel, PDF, image, video and diagram files included), and in the assistant's reply, whether the path is absolute or relative to the repository, in backticks or in plain text, and whether or not Write to Repo is on. Removing a file from the panel, or resetting the session, removes its links. A file that is not in the panel, a file that was only read, or a path inside a fenced code block, is not linked. Earlier messages update their links at once when a file joins or leaves the panel.

The diff window is its own resizable, non-modal window — keep chatting while you review. Features:

- **Side-by-side panes** — original on the left (deletions red), modified on the right (additions green), line-aligned with padding rows.
- **AvalonEdit editors** — line numbers, monospaced font, text selection.
- **Synchronised scrolling** — always on.
- **Next / Previous change** — toolbar buttons or keyboard shortcuts (default `F8` / `Shift+F8`, configurable). Opens scrolled to the first change.
- **Ignore-whitespace toggle** — when on, indentation/trailing-whitespace edits within a line aren't flagged; blank-line add/delete still shows. Persists across sessions.
- **Change-overview minimap** — one tick per changed row; click to jump.
- **Title-bar summary** — `N additions, M deletions` with the file path.
- **Window position remembered**; **one window per file** (re-clicking focuses the existing window); **Escape closes**.

### Backups

Every write tool backs up the target first, to `.coda/backups/{yyyyMMdd_HHmmss_NNNNNN}/{relative-path}/{file}`. Retention is configurable (default 7 days; 0 keeps backups for ever). To restore a file, ask Codayak to restore it; it uses the `ListBackups` and `RestoreBackup` tools. When the repository is a git work tree, Codayak adds `.coda/` and `.codaignore` to the repository's local exclude file (`.git/info/exclude`) the first time it creates either, so they never show up as changes; your `.gitignore` is never edited.

That now includes **CreateDocument**. Creating a file refuses to overwrite one that already exists (the check is the filesystem's own, so `document.cs` and `Document.cs` count as the same file) unless the model passes `overwrite=true` — and then the previous version is backed up first and the tool result names the backup path. If the backup cannot be taken, nothing is written. A blank file name is refused when writing into a repository, so the `document.<ext>` default can never land on top of one of your files.

**What the result of a file edit tells you.** Every PatchFile and CreateDocument result ends with the same lines, so you never have to guess whether a file needs tidying before you commit it:

- `Formatting: <formatter>, <level> — <outcome>` names the formatter that ran (Roslyn for C# and Visual Basic, the canonical T-SQL layout for SQL, indentation only for web markup, JSON indentation, or alignment of inserted lines) and the level it ran at. At full file it states that the whole file is consistent with no manual Format Document needed; at edited code only it gives how many lines were formatted and that every other line is byte-identical. `Formatting: off — written exactly as supplied` means no formatter ran; the lines you write still keep the file's own tabs or spaces, which the `Indentation:` line states. If formatting was skipped the line says why — a syntax error, a markup file whose structure could not be read with certainty, or a file type with no formatter — and what to do next. A request for more than the setting allows adds a line before it, for example `Formatting: full requested but the setting allows edited code only — edited code only applied`.
- `Encoding: <encoding> (BOM yes/no, CRLF/LF) preserved` is checked against the bytes that were written. A new file reports where its encoding came from (`.editorconfig` or the UTF-8 default). If anything could not be kept, the line starts with `WARN` and names it.
- `Untouched lines: byte-identical (N of M)` (PatchFile) compares every line outside your patches before and after. When the formatter changed lines you did not edit, the line gives the count and the first three line numbers.
- `Indentation: tabs kept — 3 written lines converted from spaces` (PatchFile, and CreateDocument when it replaces a file) says what was done with the whitespace at the start of the lines you wrote. They are written in the indentation the file already uses, so a tab-indented file stays tab-indented. `Indentation: spaces kept` and `Indentation: matched the file — no change needed` say the same for a space-indented file or when nothing needed changing, and `Indentation: tabs kept — 7 written lines converted from spaces (formatting off)` says the same when formatting is off, `Indentation: mixed file — written in its dominant style (tabs); 3 existing lines differ` says the file already mixed tabs and spaces, and `Indentation: written as supplied — the file has no indented line to judge by (formatting off)` says there was nothing to match. `WARN Indentation: could not decide for lines 31–33 (no indented neighbour); written as supplied` names lines that had no indented line beside them to follow. Every file you read states its indentation in its header, for example `indent: tabs (width 4)`, `indent: spaces (4)` or `indent: mixed — tabs on 12 lines, spaces on 3 lines`.

**Formatting never changes what your code does.** Before anything is written, Codayak compares the formatted text with the text it came from. It must hold the same code, every comment in the same order and no new syntax error. If it does not, the formatting is dropped, the file is written exactly as supplied, and the `Formatting:` line says what would have changed and where, for example `Formatting: T-SQL canonical skipped, full file — it would have changed the code at line 12 ('SELECT' and 'TOP' would have been joined), so the file was written exactly as supplied`. This applies to every file type at every level.

Codayak's assistant reads these lines and does not advise formatting or re-encoding files by hand unless the result says the formatter was skipped.



### Formatting after edits

Codayak formats the files it edits, so a patched file needs no manual Format Document. **Settings → Tools → Formatting**, below the Research Panel box, gives each kind of file one of three levels:

| Level | What it does |
|---|---|
| **Off** | The file is written exactly as the model produced it. Inserted lines are not aligned either. |
| **Edited code only** | Only the lines the edit changed or inserted are formatted, in the file's own indentation — tabs or spaces from `.editorconfig`, then from the file itself. Every other line stays byte-identical. |
| **Full file format** | The whole file is formatted. |

The four kinds of file, their defaults and what each level does for them:

| Setting (key) | Files | Default | Edited code only | Full file format |
|---|---|---|---|---|
| **C# and VB source code files** (`formatCSharpAndVb`) | `.cs`, `.vb` | Full file format | Roslyn formats just the edited lines, with the file's own tabs or spaces. | Roslyn formats the whole file with the file's own tabs or spaces; a new file takes them from `.editorconfig`, else four spaces. |
| **SQL script files** (`formatSql`) | `.sql` | Full file format | Only the statements that contain an edit are re-emitted in the house layout, indented with the file's own tabs or spaces; every other statement keeps its own layout. Statements are found batch by batch, so `GO` separators are fine. | The whole file is re-emitted in the house layout, indented with the file's own tabs or spaces (a new file takes them from `.editorconfig`, else four spaces); a file that does not parse is left as written. |
| **Web markup files** (`formatMarkup`) | `.html`, `.htm`, `.aspx`, `.ascx`, `.master`, `.cshtml`, `.razor`, `.xaml`, `.xml`, `.config` and project files such as `.csproj`, `.props` and `.resx` | Full file format | The nesting is worked out over the whole file, but only the edited lines are re-indented. | Re-indents the whole file. |
| **Other files** (`formatOther`) | every other type | Edited code only | Inserted lines are aligned to the indentation of the line they follow; nothing else changes. | JSON is formatted whole. A type with no formatter is treated as edited code only, and the result says so. |

A new file has no earlier content to leave alone, so Edited code only formats a whole new file exactly as Full file format does, and the result says so.

**A file with its own layout.** At Full file format, an edit formats the whole file only when that changes nothing outside the lines you edited, which is the case for a file that already follows the formatter's layout. A file laid out another way has only its edited lines formatted, and the `Formatting:` line says so: *only your lines were formatted because this file has its own layout — FormatFile formats the whole file*. To lay out the whole file, ask Codayak to format it.

Settings saved by an earlier version carry over: a switch that was on becomes Full file format and one that was off becomes Off. `formatOther` did not exist before and starts at its default.

**What markup formatting can and cannot change.** It changes only the spaces and tabs at the start of a line. It never splits or joins tags, never touches attributes or text, and never changes line endings. The lines inside `<script>`, `<style>`, `<pre>`, `<textarea>`, comments, CDATA, ASP.NET blocks (`<% %>`), Razor code (`@{ }`, `@( )`, `@if`, `@foreach`, `@* *@`), multi-line attribute values, XML text and `xml:space="preserve"` elements stay exactly as written. The indent unit comes from `.editorconfig` (`indent_style`, `indent_size`), then the file's own majority, then four spaces.

After indenting, Codayak checks that every line is identical to the original once its leading whitespace is removed and that the line count is unchanged. If that check fails, if a closing tag has no opening tag, or if a tag or block is never closed, the file is written exactly as the model supplied it and the result says why (`Formatting: markup skipped, … — …`). There is no retry and no second attempt. HTML that leaves optional end tags open, such as `<li>` or `<p>` without a closing tag, is skipped for the same reason.

**Per-call parameter.** PatchFile and CreateDocument take `formatting`: `"off"`, `"edited"` or `"full"`. Left out, the level in Settings applies. A call can only lower the level — full to edited to off — so a request for more than the setting allows is clamped to the setting and the result says so. The model leaves the parameter out for every file type, SQL included, and passes `"off"` only after the formatter gave a wrong result on that file and the backup was restored, and says so in its reply. The file's own tabs or spaces are kept at every level. At `"off"` CreateDocument also leaves HTML entities in C# and VB text alone. `formatCode` is gone. `formatSql=false` is still accepted for one more release and reads as `formatting="off"` on a `.sql` file.

**Format a file without re-sending it.** FormatFile formats a file, or the lines from `startLine` to `endLine`, where it stands, so the assistant never has to send unchanged lines back as a patch. It uses the same formatters, safety check, file encoding, repository boundary and backup as PatchFile. `level` is `"edited"` (only the range) or `"full"` (the whole file); left out, the range is formatted when one is given and the whole file otherwise. Like `formatting`, it can only lower the level in Settings. When the level for that kind of file is Off, the result says so and names the setting; nothing is written. When nothing changes, or the file no longer parses, nothing is written, no backup is made and the result gives the reason. When lines change, the result states how many, with the same `Untouched lines`, `Formatting` and `Encoding` lines as a patch. FormatFile needs Write to Repo.

---

## Tools

**Settings → Tools** lists every tool Codayak can offer the LLM, with a checkbox for each. Disabled tools are removed from the model's context to save tokens. Tools that need a repository (or Write to Repo) show a small warning chip and stay invisible to the LLM until that condition is met.

All up, Codayak offers 106 tools, plus 37 Azure DevOps and GitHub tools and 5 Team Mode delegation tools when those features are active — 148 callable tools in all. A specialist working a delegated task also gets AskLeader. Conditional tools, such as LoadSkill and the Team Mode tools, register only when their feature is active. The tools of any MCP servers you add come on top of these counts (see [MCP Servers](#mcp-servers)). The full list is at the end of this section.

### How tools are gated

- **Always available** — web search, Mermaid, image generation, Office documents (Word, Excel and PDF), document creation, search-documents (SearchDocuments + RequestDocuments — these search/read across the whole repo including `.coda/Logs/`, but never require Write to Repo since they're read-only).
- **Source-readable (read-only)** — RequestSourceFiles, ReadFileSection (read a bounded section of a large file), SearchCodebase, ListDirectory (enumerate a folder's contents): available whenever an active repo **or any reference repo / reference directory** is attached — they reach reference roots via a `[Name]` path prefix, so an active repo is not required. LoadTypeDetails, the **Build and Test** group (BuildProject, RunTests, RunProject, StopProject, ReadProjectOutput), ListBackups, and VerifyCodeQuality genuinely require an active repo.
- **Repo-required + Write to Repo (working repo only)** — the **Patch and Scaffold** group (PatchFile, FormatFile, CreateTestProject, AddProjectToSolution, RunDotNetCommand, CreateDirectory, plus the additive CopyFile / CopyDirectory), plus DeleteFile / MoveFile / DeleteDirectory / MoveDirectory and RestoreBackup. All mutation is bounded to the *working* repo — reference repos and reference directories are read-only and can never be modified.
- **Database execution (no repo required)** — **ExecuteSql** runs a SQL command against a relational database. It needs no repo and no configuration (the model supplies the connection string per call), so it's gated only on the **Database Execution** toggle. Its safety gate is a per-request human consent keyed on *initiative*, not a repo/write gate — see [Database execution](#database-execution).

> **Toggle grouping:** **Build and Test** covers read-only .NET execution (needs a repo but not write access); **Patch and Scaffold** covers write-bearing project mutation (needs Write to Repo). The **Delete and Move Files and Directories** toggle covers all four destructive operations — DeleteFile, MoveFile, DeleteDirectory, MoveDirectory — since they share the same safety semantics (always back up first, working-repo-bounded, refuse `.coda/`). **ListDirectory** rides on **Repository Tools** (read-only, like RequestSourceFiles/SearchCodebase), and **CreateDirectory** rides on **Patch and Scaffold** (write-bearing, like the other project-mutation tools). The additive **CopyFile / CopyDirectory** tools also ride on **Patch and Scaffold** rather than the **Delete and Move Files and Directories** toggle, since a copy is a non-destructive write (it leaves the source in place) — grouping them with the create-family tools.

### Advanced limits

Below the two tool-call round limits, the **Tool use limits** row, under the **Tool-Call Limits** heading, is always visible: **Balanced**, **Economy**, **Large repository** and **Long tool runs** are chips, and exactly one is highlighted. Click a chip to fill every limit from that profile; it is saved at once. When the values do not match any profile — as soon as you edit a value by hand, before you save — no chip is highlighted and the hint beside the row reads *Custom values — pick a profile to replace them.* **Reset Limits to Defaults** at the right of the row applies Balanced.

The individual values sit beneath the profile row in one section, **Advanced**, which is collapsed every time Codayak starts; open it when you need it. The defaults suit most work; change a value only when a tool result says it reached that limit — every limit message names the setting to raise, and each row's tooltip says when to change it, what you see at the limit, and the trade-off.

**Profiles** fill every value in the section from a named set, and are saved at once:

| Profile | Favours | What changes from Balanced |
|---|---|---|
| **Balanced** | The shipped defaults | Nothing — **Reset Limits to Defaults** applies this set |
| **Economy** | Lower cost | Reclaim / hard / stop fill 60 / 80 / 90 %, checkpoint minimum reclaim 10,000 tokens, search time limit 10 s, search matches 100, search file list 20,000 chars, search window 40 lines, whole-file read 1 %, keep-alive pings 0 |
| **Large repository** | Big code bases | Search time limit 60 s, search matches 500, search file list 120,000 chars, search file size limit 8 MB, search window 80 lines, whole-file read 4 %, completed wake-up retention 72 h |
| **Long tool runs** | Slow-starting apps | GUI/web settle 30 s, run-steps step time limit 45 s, completed wake-up retention 72 h; console runs keep waiting until the app exits |

The round limits are never touched by a profile. Values that are a share of the context window stay percentages, so the same preset suits a 200k and a 1M model.

| Setting | Default | What it bounds |
|---|---|---|
| Run wait seconds | 0 (until exit) | How long `RunProject` waits for a console app when the model gives no limit |
| GUI and web settle seconds | 10 | How long a graphical, web or service app is watched before control returns |
| Reclaim fill percent | 75 | Window fill at which used tool results are reclaimed (checkpoint, or the next fresh cache) |
| Hard fill percent | 90 | Fill at which older exchanges are also compacted |
| Stop fill percent | 95 | Fill at which no further tool results are accepted that turn |
| Checkpoint minimum reclaim tokens | 20,000 | Least a checkpoint round must free to be worth inserting |

| Resume trim target percent | 35 | Share of the window old tool results are cleared down to, after a pause or during a long session (20-90); 0 turns this off |
| Clean-up start percent | 66 | How full the window is when a long session is cleaned up between messages (30-90, and at least 10 above the trim target) |
| Resume trim pause minutes | 60 | Shortest pause after which that trim runs (1-10,080); a conversation resumed after a restart counts as paused |
| Resume trim keeps newest exchanges | 3 | How many of the newest exchanges stay as they are (1-100); the exchange you are sending counts as the first, and **Fewest exchanges kept in full** applies when it is larger |
| Window after restore percent | 33 | How full the selected model's context window is after Restore Session, with the newest exchanges in full (0-80); 0 restores the session summary only. See [Restore Session](#restore-session) |

**Long sessions.** A session that is never idle is kept in range too. When you send a message and the context window has reached **Clean-up start percent**, Codayak cleans up older history, tool results first: old tool results and past tool work are cleared down to **Resume trim target percent**. Older messages and replies are shortened only if the window is then still less than 20 points under the start (above 46 % with the defaults), and only as far as that. It is skipped when it would free less than 5 % of the window while the provider's cache is still in use. The start is always at least 10 points above the target; when your two figures are closer than that, the target plus 10 is used. The next clean-up runs once the window has reached the start and has grown at least 20 points since the last one ended. After a pause, the start does not apply: the resume trim below runs whenever the window is above the target.

**Fewest exchanges kept in full** and **Most exchanges kept in full** work by number of exchanges and shorten past tool work. This clean-up works by how full the window is. It always keeps the newest exchanges as they are, taking the larger of **Fewest exchanges kept in full** and **Resume trim keeps newest exchanges**.

Older messages of yours and older replies are cut to an opening excerpt, and to one line only when that is not enough; a message that holds more than has to be freed keeps as much of its opening and its end as there is room for. The chat you see is unchanged, and saving the conversation keeps the full text. The status line shows "Older conversation was shortened to free room in the context window." When very long exchanges are among the newest ones, the window can stay higher.

**Resume trim and cache memory.** The first message after the provider's prompt cache has lapsed writes the whole conversation again whatever Codayak does. When a conversation has been idle for the resume pause and its context is above the resume trim target, Codayak therefore trims it before that message, at a cold point of the cache, when nothing warm is lost: older tool results are replaced, oldest first, by a note that says the result was removed and can be fetched again, and older exchanges collapse into short records. The newest exchanges are never trimmed, and older messages and replies are cut to an excerpt only as in a long session (saving the conversation keeps them in full); in older exchanges, attached files become a short reference and the assistant's intermediate text and tool results become a one-line summary of each action. The trim runs once, never while a peer task is in flight, and the chat shows "Older conversation was shortened so this send is smaller." Codayak also remembers what it has learned about how long to keep the cache between your messages: the choice is saved in `cache-tier-state.json` next to the settings file and loaded at the next start. **Lifetime choice trusted days** under **Settings → Tools → Advanced** sets how many days that memory is trusted (default 14; 1-365). Tool descriptions and the tools guidance no longer repeat each other, and the lists of configured connections, registered test accounts and registered test databases are stated once in the system prompt; **Duplicate sentence minimum characters** under **Settings → Tools → Advanced** sets the shortest sentence that is sent once (default 60; 20-400).

**Digests of large results.** Result digesting replaces a large tool result with a short summary written by a worker as the result arrives, and the original stays retrievable by its handle. A large result is sent again with every later request of the conversation. When the worker pool has a worker that costs no more than the main model, a result such as a code search, a document search, a web search or a video analysis that reaches **Digest results from tokens** (6,000; 1,000–200,000; 0 turns digesting off) is replaced, when it first arrives, by a short digest written by that worker. A code or document search keeps its header, its list of matching files and every matched line with its file and line number exactly: only the context lines around the matches are condensed, and when leaving them out is enough they are left out without a worker. The digest's first line says which it did. The first line of the digest names the tool, the sizes, the worker and a handle, and `ReadFullResult` gives back the full result by that handle: whole, by line range, or around some text. A handle whose result has been removed says which call to run again. File and document reads, directory listings, work items, issues and pull requests, run output, UI snapshots, edits, build and test output, trust reports, team results and anything with a picture or an error are not digested for cost; a digest that cannot be made in time leaves the result whole, and a result already in the conversation is never changed afterwards. A large query result of `ExecuteSql` needs no worker: Codayak itself condenses each result set to its column names, its row count, the first rows and the line range of the rest, and `ReadFullResult` gives back any rows by line range or by a value to search for; a result below **Digest results from tokens** arrives whole. A result larger than the room left in the conversation, from any tool and a file read included, is summarised by a worker in the same way, so the model knows what it holds and reads the exact part it needs with `ReadFullResult`. Codayak works out the room from the model's window and what the conversation already holds, so nothing needs setting. The summary covers as much of the result as the room would have held and says so when the result was larger. When no worker can summarise it, the result is delivered a part at a time, each part saying how to read the next. **Digest large results on a worker** (on), **Digest length tokens** (800; 200–4,000), **Digest time limit seconds** (20; 5–120) and **Full results disk space MB** (256) are under **Settings → Tools → Advanced**. Full results are kept as temporary files outside your repository and are removed when the message that carries them is compacted out of the conversation, when you reset the conversation and when Codayak closes.

| Setting | Default | What it bounds |
|---|---|---|
| Search time limit seconds | 20 | Longest one `SearchCodebase` / `SearchDocuments` call may run. A search that reaches it returns what it found, says how far it got, and says it can be limited to a folder with `path` or the limit raised |
| Search matches | 200 | Most matches shown in detail per search (10–2,000) |
| Search file list characters | 40,000 | Largest matching-files list a search returns |
| Search file size limit MB | 2 | Largest file a search reads |
| Team rules size characters | 40,000 | Largest part of the Coding Style Rules and of the Pull Request Review Rules sent with each message; a longer block is cut at a complete line and the cut says how much was kept |
| Worker style rules characters | 32,000 | Largest part of the Coding Style Rules each Coordinator worker receives |
| Search window lines | 60 | Lines on each side of a match for a `searchText` read |
| Whole-file read percent | 2 | Largest file a read with no line range or search text returns whole |
| Excel rows per sheet | 100,000 | Most data rows `CreateExcelDocument` writes to one sheet |
| Excel sheets per workbook | 50 | Most sheets `CreateExcelDocument` writes to one workbook |
| Excel column width limit characters | 60 | Widest a column sized from its content may be |
| Excel conditional formats per sheet | 200 | Most conditional formatting rules the Excel tools write to one sheet |
| Excel merged ranges per sheet | 500 | Most merged ranges the Excel tools write to one sheet |
| Excel styles per workbook | 4,000 | Most cell styles one workbook may hold; Excel itself allows 64,000 |
| PDF pages shown per request | 20 | Most PDF pages shown to a model as images in one request |
| PDF page resolution dpi | 150 | Detail of a PDF page when it is shown to a model |
| PDF pages per document | 500 | Most pages `CreatePdfDocument` writes to one PDF |
| Hover hold time milliseconds | 1,200 | How long `DesktopHover` and `BrowserHover` rest the pointer before returning, 100 to 10,000 |
| Pointer move time milliseconds | 120 | How long each desktop pointer move takes however far it goes — fast at first, slowing near the target; 0 jumps straight to it, up to 2,000 |
| Picture size limit pixels | 1,568 | The longest side a picture may have before it is scaled down, 512 to 4,096 |
| Database row limit | 200 | The most rows one database query returns unless the request asks for another limit, 1 to 10,000 |
| Database command time limit seconds | 30 | The longest one database command may take unless the request asks for another limit, 5 to 600 |
| Folder operation file limit | 1,000 | The most files one `CopyDirectory`, `MoveDirectory` or `DeleteDirectory` call may touch, 1 to 1,000,000. A folder holding more is refused and the result names this setting and says how to raise it |
| Lifetime choice trusted days | 14 | How long the saved cache lifetime choice of the main chat is trusted before the chat starts from its default again, 1 to 365 |
| Settings review days | 14 | How many days of Codayak's own log Optimise My Settings looks at when it reviews how you use Codayak, 1 to 365 |
| Duplicate sentence minimum characters | 60 | The shortest sentence that is sent once when a tool description and the tools guidance both carry it, 20 to 400 |


Most other tabs have an **Advanced** section of the same shape for their own limits: Worker Models, LLM Models, Web Search, Trust Engine, Skills, Memory, General (download sources) and Self-Hosted LLMs. Every Advanced section opens collapsed each time Codayak starts, whatever you did in an earlier session; opening one lasts until you close Codayak. At the bottom of every open Advanced section, **Reset Advanced to Defaults** puts every setting in that section back to its default value after you confirm, saves them, and leaves the rest of the tab as it was; the tab's own **Reset … to Defaults** button sits at the bottom right of the page. The limits for attached files are described under [Attaching files to your message](#attaching-files-to-your-message), the task list limits under [Session task list](#session-task-list) and the Git limits under [Git tools](#git-tools).

### Tools Managed Elsewhere


A few tools have their own gates, called out at the bottom of the Tools tab with links to where they're configured:

- **SearchLearningMemory** and **CreateLearningMemory** — gated by **Settings → Memory → Enable Learning Memory**.
- **LoadWorkingSet** — always available whenever a repository is loaded; no toggle. Configured on **Settings → Code Map**.
- **LoadSkill** — registered only while **Enable skills** is ticked on **Settings → Skills** (the master switch, on by default) AND at least one enabled skill exists. **ReleaseSkill** is registered with it and lets the assistant release an active skill when you move to different work.
- **SearchSkills / CreateSkill / UpdateSkill** — registered only while **Enable skills** AND **Allow Codayak to propose skills** are both ticked on **Settings → Skills** (proposals off by default): let the assistant *propose* a skill, saved disabled until you enable it (see [Skills Codayak proposes](#skills-codayak-proposes)).
- **AddTask / ListTasks / CompleteTask** — the assistant's scheduled follow-ups; ride the **Repository Tools** toggle, no repo required (see [Scheduled wake-ups](#scheduled-wake-ups)). The four session task list tools, `Coda_Tasks_TaskList_Add`, `_Update`, `_Ask` and `_Complete`, and the three session rule tools, `Coda_Tasks_Rules_Add`, `_Remove` and `_List`, ride the same toggle (see [Session task list](#session-task-list) and [Session rules](#session-rules)).
- **LoadTypeDetails** — gated by the *Repository Tools* toggle (the same one that gates RequestSourceFiles and SearchCodebase) plus a loaded repo; the skeleton-vs-full threshold is on **Settings → Code Map**.
- **VerifyOutput (Trust Engine)** — always available to call manually; how readily the assistant starts it on its own is set by **Self-verify** on **Settings → Trust Engine**.
- **FindTools** — offered only to a self-hosted LLM, and used only while a conversation runs in compact mode (see [Compact prompt for self-hosted models](#compact-prompt-for-self-hosted-models)).
- **ADO_*** / **GH_*** — managed via the master **DevOps** toggle; per-platform credentials on **Settings → DevOps**. A blank credential silently disables that platform without affecting the other.

### The full tool list

| Tool | Purpose |
|---|---|
| RequestSourceFiles | Load full file contents from the repo |
| ReadFileSection | Read a bounded section of a large source file — a window around a search phrase, or an exact line range — instead of the whole file. Reaches the active repo and any reference repo or directory. Read-only. |
| SearchCodebase | Search source files across the active repo and any reference repos/directories — plain text or regular expression, with surrounding context, or just a per-file match count. Skips generated and minified artefacts (SearchDocuments covers those). An optional `path` limits a search to one folder, file or file pattern (`Lloyds.Web/Controllers`, `Database/**/*.sql`, or `[Name] src` for a reference repository), the quick way to search one part of a very large repository; an unknown folder is named in the reply and nothing is searched. Shows at most 200 matches in detail per call and says how many more there were (see [Context protection and result limits](#context-protection-and-result-limits)). Read-only. |
| LoadTypeDetails | Fetch full member detail for a type (skeleton-map companion) |
| FindTools | Self-hosted LLMs only, in compact mode: find tools by what you need to do and load them for the next step. Asked for the team rules, it returns their full text. |
| ListDirectory | List the files and sub-directories in a folder (optionally recursive) — sees the non-source files the code map omits. Works on the active repo and reference repos/directories. Read-only. |
| PatchFile | Surgical find/replace, line-range or marker-based edits — every patch auto-backs-up the original |
| FormatFile | Format a whole file, or a range of its lines, in place without the assistant sending any text. Follows the level set under **Settings → Tools → Formatting** and writes nothing, and makes no backup, when that level is off or the file is already formatted |
| CreateDocument | Create any **new** text file. With Write to Repo on, writes into the repo at the supplied `subPath`; otherwise into the session output folder. Refuses to overwrite an existing file unless `overwrite=true`, in which case the previous version is backed up to `.coda/backups/` first and the backup path is reported; a blank file name is refused inside a repo |
| DeleteFile | Remove a file (with auto-backup) |
| MoveFile | Move or rename a file in one call (creates the destination directory; auto-backs-up source, and destination too when overwrite is true) |
| CopyFile | Copy a file to a new location, producing a byte-identical duplicate — the original is left in place. It can also save a picture you pasted or attached in the chat, or a screenshot Codayak took, into the repository: ask for it by name, or by its full path when more than one file has that name. Needs Write to Repo. Creates the destination directory as needed; refuses `.coda/`, any other file outside the repo, directories, and an existing destination unless `overwrite=true` (which backs up the existing destination first). Duplicating a `.cs` file copies its type declarations verbatim, so the copy needs its type/namespace renamed before it will compile. |
| CreateDirectory | Create an empty directory (parent directories created as needed). For a genuinely empty folder only — CreateDocument and MoveFile already create a file's parent folders automatically. Refuses `.coda/` and outside-the-repo; creating an existing directory is a harmless no-op. |
| MoveDirectory | Move OR rename a whole directory in one call. Backs up every file in the subtree first; creates the destination's parents; refuses the repo root, `.coda/`, moving a folder into its own descendant, an existing non-empty destination, and a folder holding more files than **Folder operation file limit** (1,000 by default). |
| CopyDirectory | Copy a directory and all its contents to a new location, producing a byte-identical copy of the whole subtree — the original is left untouched. Creates the destination's parents; refuses the repo root, `.coda/`, a file path, copying a folder into its own descendant, an existing non-empty destination, and a folder holding more files than **Folder operation file limit** (1,000 by default). |
| DeleteDirectory | Delete a directory and all its contents. Backs up every file in the subtree to `.coda/backups/` first (recoverable via ListBackups + RestoreBackup). Refuses the repo root, `.coda/`, a file path, and a folder holding more files than **Folder operation file limit** (1,000 by default). |
| BuildProject | Run `dotnet build`, return errors + warnings. The model can name a build configuration such as Release; without one the project's default (Debug) is built |
| RunTests | Run `dotnet test`, return pass/fail + failure details. A run has no time limit: the status line counts the tests that have finished and a bar shows how far the run has got, measured against the last run of the same tests. It is stopped only on **Cancel**, or when no test has finished for ten minutes (longer for a suite of slow tests), and the result then names the last test that finished. The model can name a build configuration such as Release to test that build instead of the default. When tests fail, the result ends with the filter that runs only those tests again |
| RunProject | Run a .NET app with `dotnet run`. **Two modes:** `waitForExit=true` (the default for console apps) waits until the app exits and returns stdout, stderr and the exit code — there is **no time limit** unless the model passes `maxWaitSeconds` (or you set **Run wait seconds** in **Settings → Tools → Advanced**), and even then the app is **not** killed, the model just gets a still-running result; only the chat **Cancel** button ends a long run, and while it waits the status bar shows `Running <project> — 2 m 30 s, 1,204 output lines so far` every 30 s. `waitForExit=false` (picked automatically for WinExe/desktop projects and `Microsoft.NET.Sdk.Web` projects unless the model sets it) returns once the app has *settled* — it exited, printed a listening/ready line, or the **GUI and web settle seconds** window (default 10) passed — with `=== RUN RESULT: RUNNING ===`, the `Pid` and the output so far, and leaves the app running. The result always says which mode was used and why. Cancel during the settle window kills the app; afterwards it stays until StopProject. The model can also pass environment variables as `NAME=value` entries (for example `ConnectionStrings__Default` or `ASPNETCORE_URLS`); they apply to the started app only, a value can use a `{{secret:name}}` placeholder for a secret you registered with `/secret` (filled in when the app starts and never shown), and names that change how dotnet itself runs, such as `PATH` or `DOTNET_ROOT`, are refused. The app is started with its launch profile (the first `Project` profile in `Properties/launchSettings.json`: its variables, URL and arguments), and an entry the model passes always wins over the profile. `DOTNET_ENVIRONMENT` and `ASPNETCORE_ENVIRONMENT` are one setting: naming either sets both to that value, and naming both keeps each as given. The result states the hosting environment the app was started with. |
| StopProject | Stop an app RunProject left running: kills its whole process tree and reports the exit code and elapsed time (no pid = the most recent). Apps still running when Codayak exits or you switch repositories are stopped automatically. |
| ReadProjectOutput | Return the new stdout/stderr of an app RunProject left running since the last read, with a line cursor (`sinceLine`) for the next call. Output is kept in a rolling 50,000-character buffer — the newest lines win. |
| CreateTestProject | Scaffold xunit/nunit/mstest project + project reference |
| AddProjectToSolution | Add an existing .csproj to a .sln or .slnx solution |
| RunDotNetCommand | A `dotnet` command from a short list (add, list, restore, clean, pack, new, sln and similar). Running a program, installing tools or templates, publishing, build targets, response files and paths inside `.git` or `.coda` are refused. The list does not make a repository you do not trust safe: restoring or packing runs the build files of that repository, such as `Directory.Build.targets`. |
| ExecuteSql | Run a SQL command against SQL Server, PostgreSQL, MySQL/MariaDB, SQLite, or Oracle (bundled ADO.NET drivers). Needs no repo — the model supplies the engine + connection string per call. Human-consent gated by initiative (see [Database execution](#database-execution)); results return as JSON (row-capped) or rows-affected, and any database error is returned verbatim. |
| SaveTestDatabase | Save a test database to **Settings → Testing** when you ask for it in that turn; refused otherwise. Read-only unless you ask for read/write. See [Settings → Testing](#settings--testing-accounts-databases-and-contact-details). |
| SaveTestAccount | Save a test account to **Settings → Testing** when you ask for it in that turn; refused otherwise. |
| ListBackups | Browse `.coda/backups` |
| RestoreBackup | Restore a file from backup — the preferred way to undo a recent mutation (byte-identical, no patch drift) |
| VerifyCodeQuality | Whole-repository build + test + security scan + spec compliance (the map-based pipeline; also the Trust Engine's fallback when no session change list exists) |
| VerifyOutput | **Trust Engine** — verifies the session's changes across seven aims (compile, tests & coverage, code style, UI style, security, spec, lessons) and returns a trust band, a 0–100 quality score, evidenced findings with `file:line`, what was NOT ASSESSED, and a persisted report. See [Trust Engine](#trust-engine-verification). |
| AcceptFinding / DeferFinding | Record that you accepted a trust-report finding as not a defect, or want to deal with it later, with your one-line reason. The assistant uses them only when you ask (see [Accepting findings, the ledger and known failing tests](#accepting-findings-the-ledger-and-known-failing-tests)) |
| SearchInternet | Web search through the provider chosen in **Settings → Web Search** (LLM Provider, Serper, Tavily, SerpAPI, Brave or Microsoft Web IQ) + real-Chrome page fetch. Output is headed with the provider used; SerpAPI surfaces Google's AI Overview first when Google shows one, labelled by source; a result whose provider already read the page (Microsoft Web IQ) shows its passages and is not opened |
| ReadImage | Look at ONE image file on disk and reason about it — a screenshot, diagram, UI mock-up, generated image or asset. Accepts a repo-relative path, `[Name] path` for a reference repo/directory, or an absolute path inside the repo, a reference root or the session output folder; `.coda/backups` snapshots are readable too. PNG, JPG/JPEG, GIF, WEBP, BMP, TIFF, ICO, HEIC/HEIF, AVIF (HEIC and AVIF need the matching Windows codec installed); an image in a format the model cannot take is converted for it; an SVG is rasterised to PNG; a PDF is shown page by page with `pages` (see [PDF documents](#pdf-documents)). Large images are downscaled; files over 25 MB are refused. Needs a model that can see images — a text-only model gets a clear refusal |
| SearchDocuments | Search NON-SOURCE files across the whole repo — generated artefacts, stray docs/READMEs, and Codayak's own `.coda/Logs/` (excludes `.coda/backups`). Complements SearchCodebase, which refuses `.coda/`. Takes the same optional `path` to limit a search to one folder, file or file pattern. |
| RequestDocuments | Read a non-source file (docs, logs, data — including files under `.coda/` such as `.coda/Logs/debug.log`), whole or as a bounded section. The reading counterpart to SearchDocuments. |
| RenderMermaidDiagram | Generate Mermaid charts as HTML |
| GenerateImage | Multi-provider image generation — OpenAI, Stability AI, xAI, Google. Image-to-image (a reference image plus a prompt) runs only on models Codayak has probed as edit-capable; the result line states the mode, provider, model and reference used, and a reference name that cannot be resolved is refused rather than silently ignored; an optional `subPath` groups related images in a sub-folder of the Images folder |
| EditImage | Erase or repaint a **region** of an existing image while everything outside it stays pixel-identical — give it one or more rectangles (pixel or fractional coordinates) or a mask image, plus a prompt for what should fill the area. Stability and OpenAI only. The output is backed up and attached for the model to review (see [Image generation](#image-generation)) |
| GenerateVideo | Text-to-video, or image-to-video with `referenceImageName`, on xAI (Grok Imagine) and Google Veo — saved as `.mp4`. `continueFrom` starts a clip from the last frame of an earlier one, so a video longer than one clip can be made in parts. The wait grows with the length of the video you ask for; if the job is still running when it ends, the tool returns a job id and you collect it later with `jobId` instead of resubmitting (see [Video generation](#video-generation)) |
| ReadVideoFrame | Take one picture from a video clip (its last frame unless you give a time) at the clip's own size, save it as a PNG and show it to the assistant, so it can write the next part of a longer video from what is on screen |
| JoinVideos | Join video clips, with their sound, into one `.mp4` in the order given |
| AnalyseVideo | Watch a video file and return a timestamped written description to reason about (runs on Google Gemini regardless of the chat model). The wait grows with the length of the clip; if Google is not done by then the tool returns a job id to collect with `jobId` — the clip is never uploaded twice (see [Video generation](#video-generation)) |
| CreateWordDocument | .docx with headings, tables, embedded images; can base the output on an attached `.dotx`/`.docx` template (inherits its styles, headers/footers, and page setup); an optional `subPath` groups related documents in a sub-folder of the output folder |
| CreateExcelDocument | Formatted .xlsx from a JSON or Markdown description: bold header row, typed cells, formulas (`=SUM(B2:B9)`), cell and column styling (fills, fonts, borders, alignment), conditional formatting, merged cells, number formats, column widths, frozen panes, filters and totals formulas; can write into an attached `.xlsx`/`.xltx` template (see [Working with Office documents](#attaching-files-to-your-message)) |
| EditWordDocument | Change an existing `.docx` in place: replace text, replace or delete the content under a heading, insert or append Markdown, write table cells, refresh the table of contents, set title, author and subject. Layout, styles, headers and footers are kept. Originals are never replaced unless `overwrite` is set |
| EditExcelDocument | Change an existing `.xlsx`: set cells (values, formulas, styles), append rows, add, rename or delete sheets, set column widths, add conditional formatting, merge or unmerge cells, clear ranges, set title, author and subject. Originals are never replaced unless `overwrite` is set |
| CreatePdfDocument | PDF from Markdown: headings, lists, tables, images, rules, page breaks, header and footer text, A4 or Letter, optional embedded `.ttf` font |
| EditPdfDocument | Merge, split, extract, delete, reorder and rotate PDF pages; append pages; stamp text or an image; set title, author and subject. Originals are never replaced unless `overwrite` is set |
| ADO_* | Azure DevOps work items, wiki, pull requests. Every tool takes an optional `connection` argument naming one of your configured connections; results are headed `Connection: …` |
| GH_* | GitHub issues, wiki, pull requests. Same optional `connection` argument and `Connection: …` heading |
| mcp__* | The tools of the MCP servers you add under **Settings → Tools → MCP Servers**. Each name starts with `mcp__`, then the server name, then the tool's own name (see [MCP Servers](#mcp-servers)) |
| GitStatus / GitDiff / GitLog / GitBranch / GitCommit | Show the branch and what changed, compare the working tree, the index or two branches, list recent commits, list branches, and — with **Write to Repo** on — create and switch branches and commit. `GitCommit` is advertised only while **Write to Repo** is on. Push, pull, fetch, merge, rebase, reset, stash and tags are not offered (see [Git tools](#git-tools)) |
| Coda_Workers_Offload | Hand read-only research, verification, summary and short-decision tasks to the workers, which run them in parallel (conditional — offered only while at least one worker is enabled; see [Handing tasks to workers](#handing-tasks-to-workers)) |
| ReadFullResult | Give back the full text of a large result that was replaced by a digest, by the handle on the digest's first line (conditional — offered while **Digest large results on a worker** is on; see [Advanced limits](#advanced-limits)) |
| ExecuteMultiFileTask | Coordinator for 6+ file generation tasks (see [The Coordinator](#the-coordinator-multi-file-builds)) |
| LoadTaskManifest / ResumeTask | Resume an interrupted Coordinator build |
| SearchLearningMemory | Search persistent memory for relevant past lessons |
| CreateLearningMemory | LLM-initiated memory creation when it discovers a durable lesson (strict gating; shares the dedup/budget/evolution machinery with user- and system-created memories) |
| LoadWorkingSet | Dependency-aware file bundle for cross-cutting work — embedding-matched seeds expanded along the dependency graph, each file annotated with why it was included (see [Repository intelligence](#repository-intelligence)) |
| ReadHelpDoc | Read Codayak's own README, user guide or EULA, so the assistant can answer "how do I…" (and licence) questions about Codayak itself. It reads the part asked for — the lines around a search text, or a line range — and a long document asked for with no part returns its contents list with each section's lines |
| OptimiseSettings | Review how you use Codayak and propose settings that lower your costs without lowering the quality of the work; offered in the main chat only and loaded on demand. `review` returns the settings it may change, with their value now, default and accepted range, and figures worked out from Codayak's own log (never the log itself). `apply` lists each change for you to confirm and writes it only after you choose **Apply** |
| DeliberateResearch | Fan a research panel of worker models out over one question (see [Research panel](#research-panel)) |
| BrowserOpen / BrowserSnapshot / BrowserClick / BrowserType / BrowserWait / BrowserClose | Drive a real Chrome session to test a web UI interactively — open the site, snapshot its elements (including script-driven widgets such as custom tab strips), click and type through flows, wait for text or the network to settle, and verify the result. Every screenshot is also saved as a PNG under the session output folder's `Screenshots/` directory. Clicks can be right-, double- or Ctrl/Shift-clicks, and a JavaScript `confirm` / `alert` / `prompt` the page raises is answered (accepted by default) and reported — see *JavaScript dialogs* below. Credentials pass as registered-secret placeholders, never plain text. Pages on disk open too, by path or as `file:///C:/…` URLs; a file outside the repository and session folders asks first. Gated by **Settings → Tools → Browser UI Testing**; the page-load timeout and extra Chrome switches are under **Settings → Web Search → Browser Testing** (see *Browser and desktop testing settings* below). |
| BrowserPress | Press a key or key chord (`Enter`, `Escape`, arrows, `Control+Home`, `Alt+2`…) in the page, optionally at a specific element. |
| BrowserScroll | Scroll the page: a ref into view, `top`/`bottom`, one `up`/`down` step, or to a document position — and report the resulting `scrollY`. |
| BrowserClickAt | Click at pixel coordinates read off the last screenshot — the fallback for elements the snapshot cannot list. Same click options as BrowserClick. |
| BrowserHover | Rest the pointer on an element or a point read off the last screenshot, without clicking, so a hover menu or card opens — the hold time is **Hover hold time milliseconds** under **Settings → Tools → Advanced**. |
| BrowserDrag | Drag with a held mouse button between two elements or points — drag-and-drop, text drag-select, canvas selection. |
| BrowserNavigate | Browser-chrome `back` / `forward` / `reload`; the destination goes through the same origin-consent gate as BrowserOpen (a refused destination is undone). |
| BrowserConsole / BrowserNetwork / BrowserGetHtml / BrowserEvaluate / BrowserCookies | Debug the open page: console messages and page errors, the request log with bodies (failures only on request), the rendered HTML, JavaScript run in the page (asks once per site) and the site's cookies. What they return is masked by name and pattern plus your registered secrets — see [Debugging a web page](#debugging-a-web-page). |
| BrowserTabs | `list` / `switch` / `new` / `close` browser tabs — a `target=_blank` link opens a tab you can find with `list` and switch to; the last tab cannot be closed (use BrowserClose). |
| DesktopAttach / DesktopSnapshot / DesktopClick / DesktopType / DesktopClose | The desktop counterpart: attach to a running Windows app (WPF, WinForms, Win32) through UI Automation — or launch one from its `.exe` path (a full path always starts a fresh process and never attaches to a copy you already have running) — then snapshot, click and type to test it. Screenshots are saved under `Screenshots/` like the browser tools; clicks support the same right-/double-/Ctrl/Shift-click options. `DesktopSnapshot` takes `mode` = `tree` (the default), `screenshot` or `display` — see *Dialogs Codayak cannot see* below. Gated by **Settings → Tools → Desktop UI Testing**. |
| DesktopClickAt | Click at pixel coordinates read off the last DesktopSnapshot screenshot — for controls UI Automation cannot see. Confined to the attached app's own windows. |
| DesktopHover | Rest the pointer on a ref or a point read off the last DesktopSnapshot screenshot, without any button press, so a tooltip or hover menu opens; `screenshot` = `true` attaches a picture taken at the end of the hold with the open tooltip included, because a tooltip closes a few seconds after it opens. Confined to the attached app's own windows. |
| DesktopDrag | Drag with a held mouse button inside the attached app — same shape as BrowserDrag; both endpoints must lie inside the app's own windows. |
| DesktopPress | Press a key or chord in the attached app — same vocabulary as BrowserPress (`Escape`, `Enter`, `Control+Tab`, `Alt+F`…). Optionally focuses a ref first; ref 0 presses at the window's focused control. Keys are never secrets. |
| DesktopScroll | Scroll a ref'd element (UIA ScrollPattern, ScrollItemPattern, or the mouse wheel over it) or wheel-scroll at screenshot coordinates — `up`/`down`/`left`/`right`, 1–20 notches. |
| DesktopRunSteps | Run a known sequence of steps against the attached app in one call — one step per line, elements named rather than referenced, stopping at the first failing step; see *Several steps in one call* below. |
| BrowserRunSteps | The browser counterpart of DesktopRunSteps: the same steps against the open page in one call. |
| LoadSkill | Load a skill's full body on demand (conditional — registered only while at least one enabled skill exists; see [Skills](#skills)) |
| ReleaseSkill | Release an active skill because you stopped using it or changed to different work (registered with LoadSkill; see [Active skills](#active-skills)) |
| SearchSkills | Search the whole skill library (enabled *and* disabled) by name/description substring and word overlap; reports each hit's enabled state and whether Codayak proposed it. The assistant calls it before proposing a skill (see [Skills Codayak proposes](#skills-codayak-proposes)) |
| CreateSkill | Propose a new skill (`name`, `description`, `body`, optional `force`). Saved **disabled** and marked *Proposed by Codayak*; refused when the name exists or the description near-duplicates an existing skill (≥ 0.8 word overlap) unless `force=true`. Caps: description 300 chars, body 20,000 chars |
| UpdateSkill | Edit the `description` and/or `body` of a skill Codayak proposed. User-authored skills are refused ("ask the user to edit it in Settings → Skills"); the Enabled flag is never changed |
| AddTask | Schedule a wake-up for the assistant itself (`title`, `dueInMinutes` **or** `dueAtUtc`, optional `note`; due 1 minute – 7 days). Used *instead of* "I'll check back shortly" — when the task falls due Codayak wakes the assistant with a `⏰ SCHEDULED TASK DUE` message (see [Scheduled wake-ups](#scheduled-wake-ups)) |
| ListTasks | List the scheduled tasks with id, status (Pending / Fired / Completed), due time and title, followed by the session task list |
| CompleteTask | Mark a scheduled task done by `id` — a completed task never wakes the assistant again |
| Coda_Tasks_TaskList_Add / Coda_Tasks_TaskList_Update / Coda_Tasks_TaskList_Ask / Coda_Tasks_TaskList_Complete | The session task list: add an item, change its state, ask you a question that waits on you, and mark an item done with a one-line resolution (see [Session task list](#session-task-list)) |
| Coda_Tasks_Rules_Add / Coda_Tasks_Rules_Remove / Coda_Tasks_Rules_List | The session rules: record a rule you set for how the work is done, remove one, and list them (see [Session rules](#session-rules)) |
| ListTeamPeers / DelegateTaskToPeer / GetPeerTaskResult / CancelPeerTask / AnswerPeerQuestion | Team Mode delegation tools (conditional — registered while leading a session with ≥1 connected peer; AnswerPeerQuestion passes your answer to a specialist's escalated question; see [Team Mode](#team-mode)) |
| AskLeader | Peer-side: ask the session leader a blocking question mid-task (conditional — available to a specialist during a delegated task; see [Team Mode](#team-mode)) |

### Scheduled wake-ups

When the assistant needs to come back to something later — a Team Mode peer that has not reported yet, waiting for you to rebuild, a follow-up it owes — it used to narrate "I'll check back shortly" with nothing behind the words. **AddTask** gives it a real timer instead: it records a title, an optional note and a due time (1 minute to 7 days ahead), and when the task falls due Codayak wakes the assistant with a `⏰ SCHEDULED TASK DUE — '<title>' (id …)` message naming the task. The assistant then does the work (or calls AddTask again to reschedule) and calls **CompleteTask**; it is told never to poll in the meantime.

- **Where the wake-up goes.** The prompt travels through the same auto-resume path a Team Mode deliverable uses: sent immediately when the chat is idle, held until the current response finishes when one is streaming, and discarded if the task is completed or deleted before it is released. A fired task is marked **Fired**, not completed — it stays in the list until the assistant closes it.
- **When not to schedule.** A task delegated to a Team Mode peer already wakes the assistant when it completes, so the assistant is told **not** to add a redundant AddTask fallback for a delegation — AddTask is reserved for waits with no built-in notification (external processes, humans, UI settle time), and several pending checks are consolidated into one wake-up rather than one timer each.
- **Rails.** At most six wake-ups per hour (extra ones are deferred and logged); a wake-up never fires while another auto-resume is being dispatched; every fire is written to the log.
- **The list.** The **Operations** page has a panel, *Codayak's task list*, whose second section, *Scheduled wake-ups*, lists them — title, due time and status, with a **Remove** button per row. It refreshes as wake-ups are added, fired or completed, and says `No scheduled wake-ups` when there are none. The times count down while the list is on screen, refreshing every 30 seconds, and stop while the list is hidden or the window is minimised. A row reads **Pending** until it is due, **Due** once the wake-up has fired and is waiting to be closed, and **Done** when it is finished, the same word the task list uses. Times read `in 12 min` or `12 min ago` under an hour, `in 3 h` or `5 h ago` under two days and `in 2 d` or `7 d ago` beyond; the row adds the date when the day is not today, and its tooltip gives the exact date and time. A finished wake-up is removed by **Clear Done** and, on its own, after **Completed wake-up retention hours**; a wake-up that is pending or due is never removed.
- **Where it lives.** One file for your Windows profile, `MyDocuments/Codayak/tasks.json`, whichever repository is open; up to **Wake-ups kept** (default 50) wake-ups are kept, and when the list is longer the oldest finished ones are removed first, so a wake-up that is still to come is never lost. Each wake-up belongs to the conversation that scheduled it: a new or reset conversation starts with none, and **Restore Session** brings back the wake-ups of the restored conversation. The section heading counts the wake-ups still to come (`Scheduled wake-ups · 2 open`) and reads `Scheduled wake-ups · all done` once every one has finished. Wake-ups saved by an earlier version belong to no conversation and are never shown or fired.
- **Gate.** The three tools ride the **Repository Tools** toggle (no repo required); there is no separate switch.

### Session task list

Every conversation has its own task list: what is open, what is waiting on you, and what was finished and how. It stops long conversations losing track of early work, and it means you never have to ask "what's still open?" — the answer is already in front of the assistant.

- **The Tasks fly-out.** A strip at the top of the chat lists only the tasks owned by **You** and reads `Tasks · 3 open`. The bar it sits in shows while you have a task or a bookmark and stays hidden otherwise. Codayak's own tasks are on the **Operations** page. Click it to open the list: items waiting on you come first, each with its question, then open items. Click a question and `Answer to #9: ` is placed in the message box. Finished items sit under a collapsed **Done (N)** footer, newest first. Every row starts with its item number in a muted style, for example `#12`, in the strip, on the **Operations** page and in the Done footer. Open rows are in item number order, after the ones waiting on you, so a label the assistant writes at the start of a title, such as `5a.`, is part of the title and not the item number.
- **Check off an item yourself.** An item owned by **You** has a check box. Ticking it marks the item done with the resolution `Marked done by you` and the time; unticking it reopens the item. An item owned by **Codayak** shows a read-only mark instead, and Codayak marks it done with a resolution; a tick on it is refused until you change its owner. The change is saved at once and the assistant is told about it with your next message. Done items show with a struck-through title. Double-click a title to rename it. **✕** drops an open item, and removes a finished one from the list. **Copy List** copies the tasks the strip shows as text, and **Clear Done** removes the finished ones among them. On the **Operations** page the same buttons act on Codayak's tasks, and **Clear Done** there also removes finished wake-ups. The status line confirms each change, for example `Task #9 marked done.`
- **Task numbers in the chat.** A task number such as `#12` in a reply is a link when it names an item on this conversation's list: it opens the strip, or the **Operations** page for one of Codayak's tasks, and highlights the row. A number that names no item stays plain text. **Go to message** on a row switches to Chat and takes you back to the message in which the task was added; if that message is no longer in the chat, the status line says so.
- **Owner.** Every item is owned by **You** or **Codayak**. The owner shows as a badge on the row and in the `[SESSION TASKS]` block (`#7 · Open · You · …`). The assistant sets it when it adds or updates an item — Codayak for its own work, You for what only you can do — and you click the badge to hand an item to the other side. A list saved before owners existed reads as Codayak's.
- **Automatic items.** A task delegated to a peer, a wake-up scheduled with AddTask and a verification queued behind a working peer appear on the list by themselves, owned by Codayak, and are ticked off when the peer's result is collected, the wake-up is completed or the queued verification runs. The assistant is told to keep the list current, and an item it added for the same work is used rather than duplicated.
- **Filters.** The chips — **All**, **Open** and **Done** — choose which of the listed tasks show. Each list shows one owner's tasks, so there are no owner chips. An item waiting on you counts as **Open**. Click **All** to clear the others; switching off the last chosen chip returns to **All**. The chat bar remembers its choice for each conversation; the Operations page keeps its own while the window is open.
- **The assistant checks off items too.** It adds an item when you give it a job with more than one step or a follow-up, when it finds work for later, or when it needs an answer from you — a question goes onto the list as **waiting on you**, owned by **You**, instead of being buried in prose. It marks each item done **as it finishes it**, not at the end of the turn, with a one-line resolution (for example `fixed in BadService.cs:36`) that shows in the fly-out under the struck-through title. A done without a resolution is refused. The tools are `Coda_Tasks_TaskList_Add`, `Coda_Tasks_TaskList_Update`, `Coda_Tasks_TaskList_Ask` and `Coda_Tasks_TaskList_Complete`; `ListTasks` returns the scheduled tasks and the session list together.
- **What the assistant sees.** The list rides in the prompt as a `[SESSION TASKS]` block whose first line counts `N open · N waiting on you · N done`. Later changes arrive in your next message as a short update rather than rewriting the block, so the conversation's prompt cache stays intact however large the changes are. The block is written again only once the cache has lapsed, or after Reset Session or Restore Session, and then it carries every change. At a context checkpoint the assistant is asked to record any resolution that is not yet on the list.
- **Saved and restored with the session.** The list belongs to the conversation: it is saved inside the session transcript and comes back with Restore Session. **Reset Session** starts an empty list; the old one stays in the transcript you saved. Restore Session brings back only the items that are still open or waiting; finished items stay in the saved file. **Restore Session** posts the restored items before the exchanges it restores in full. With Auto-save on, the list is written whenever the transcript is: at the end of every exchange, and shortly after you tick, rename, drop or hand over an item. With Auto-save off, **Save** writes the list together with the messages. A saved session that holds no list restores with an empty one.
- **Limits.** **Settings → Tools → Advanced** holds *Task list items in the prompt* (default 200; finished items are summarised first), *Task list item size tokens* (default 40), *Task list refresh budget when cold percent* (default 25), *Tasks fly-out items* (default 500) and *Completed wake-up retention hours* (default 24, range 1 to 720: how long a finished wake-up stays on the Operations page before it is removed) and *Wake-ups kept* (default 50, range 1 to 10000: the most wake-ups the list keeps; past it the oldest finished ones are removed and open ones always stay). The keep-alive and image limits are described under [Prompt caching and cost](#prompt-caching-and-cost). The task list is written again only when the cache is cold. The tools ride the **Repository Tools** toggle.

### Session rules

When you tell Codayak how you want the work done from now on — "stop asking and keep building", "limits are settings, never walls", a correction you have had to repeat — it records the rule in your words for the rest of the conversation.

- **Kept for the whole conversation.** The rules come back with every message you send, so a long conversation that is summarised or shortened never loses them. Codayak checks them before it asks you a question or makes a choice. Only rules you state are recorded, never the assistant's own conclusions.
- **See and remove them.** The rules are listed on the [Operations](#operations) page under *Session Rules*, one row each with its number and a **✕** to remove it. Until there is a rule, it reads `No session rules in this conversation.` A note in the chat says when a rule is recorded or removed.
- **Saved and restored with the session.** The rules are saved inside the session transcript with the task list and all come back with Restore Session. Reset Session starts with none.
- **Team Mode.** When you lead a team, the brief of every task given to a peer carries your rules. Workers do not receive them.
- **Limits.** **Settings → Tools → Advanced** holds *Session rule length characters* (default 200, range 40 to 1000) and *Session rules kept* (default 20, range 1 to 200). A longer rule, or one past the count, is not recorded and the assistant is told why; remove a rule to make room.


### Operations

The **Operations** button, the last of the four at the top of the activity bar (Chat, Team Mode, Meeting Assistant, Operations), opens one page for what Codayak is doing in this conversation and the repository it works in.

- **Codayak's task list.** The panel at the top is headed *Codayak's task list* with its open count, for example `Codayak's task list · 2 open`, and is collapsed until you open it. It has two sections. *Codayak's tasks* lists the session tasks owned by Codayak, with the same states and the **All**, **Open** and **Done** chips, **Copy List** and **Clear Done**; *Scheduled wake-ups* lists the wake-ups described under [Scheduled wake-ups](#scheduled-wake-ups). Each section says so in one line when it is empty. The panel follows the current conversation.
- **Your tasks stay on the chat bar.** The bar above the chat lists only the tasks owned by **You**. The assistant still sees every task, and a click on a badge hands a task to the other owner, which moves it between the two places.
- **Session Rules.** How you asked for the work to be done in this conversation, directly under the task list, one row each with a **✕** to remove it; see [Session rules](#session-rules).
- **Progress Notes.** The notes Codayak writes to itself during long jobs, under the session rules, newest first. Each shows the time it was written and its full text, which you can select and copy. The list belongs to the current conversation: **Reset Session** clears it, and after **Restore Session** it starts empty. Until there is a note, it reads `No progress notes in this conversation.`
- **Repository maps.** The map selector, **Rescan**, **Grade Flexibility** and the map preview sit under their own *Repository Maps* heading on the same page.
- **Worker Pool.** One row for every worker in the pool now. A worker is created when Codayak hands work over, from one of the worker models listed in **Settings → Worker Models**; it joins the pool, takes a later task of the same worker model while it is idle, and leaves the pool once its saved context has gone cold and it has not been used for **Session idle time minutes**. Several workers can be created from one worker model, so the pool is not limited to the number of worker models. **Worker** is the worker's name, such as *Worker 3*; hover over it for the worker model it was created from. **Model** is the model the worker runs on; hover over it for its provider. **Status** reads *Busy* and the kind of work while a task runs on the worker (hover over it for the task), *Idle · leaves in* and the time left before the worker leaves the pool, and, when its worker model has a problem, *Cooling down until* a time or *Account problem*; hover over a status for what it means. **Tasks Run**, **Calls**, **Tokens In**, **Tokens Out**, **Failures** and **Average Time** count what that worker has done since it was created, including background work you did not ask for directly, such as checks, summaries and the choice of skills and lessons. **Cache Hit Rate** is the share of the worker's input read from saved context; hover over it for the input read from the cache, written to the cache and uncached. A dash stands for a figure that has no value yet. The table updates as you watch it. It is empty until Codayak creates a worker, and then reads `Workers are created when Codayak hands work over, so none are in the pool yet.` The calls, tokens and failures of each worker model are on its row in **Settings → Worker Models**.

### Bookmarks

Mark the messages you want to come back to — yours or Codayak's — and jump straight to them from the bar above the chat.

- **Add or remove.** Hover a message and a bookmark icon appears in its header beside the time. Click it to bookmark the message; click it again to remove the bookmark. Right-click a message and choose **Bookmark message** or **Remove bookmark**. A bookmarked message keeps a filled icon and a thin accent bar down its left edge. The messages a restore posts can be bookmarked too; notes and tool activity cannot.
- **The bar.** The bar above the chat has two halves: **Tasks** on the left and **Bookmarks** on the right. The bar shows while either half has something to show or the chat holds a message you sent, and an empty half says so in one line. When the window is too narrow for both, the halves stack one above the other.
- **The Bookmarks list.** `Bookmarks · 3` opens a list under the right half: one row per bookmark in conversation order, with who wrote the message (**You** or **Codayak**), the time, and the first line of the message (hover for the whole message). Click a row, or move with the arrow keys and press **Enter**, and the chat scrolls to the message and highlights it briefly. Double-click a name, or press **F2**, to give the bookmark a name of your own: **Enter** saves, **Escape** cancels, and a blank name brings back the first line. **✕** removes one bookmark and **Clear All** removes every bookmark; both act at once, because the list belongs to this conversation and is quick to rebuild.
- **Previous and Next.** The ▲ and ▼ buttons in the Bookmarks half move to the first bookmark above or below what is on screen, scroll it into view, highlight it and mark it in the list. They do not wrap: at the last bookmark **Next** is greyed out, and at the first **Previous** is. The tooltip says where you are, for example `Bookmark 2 of 5`.
- **Chat Nav.** The △ and ▽ buttons at the far right of the bar, labelled **Chat Nav**, go to the previous or next message you sent, without a bookmark: the chat scrolls so that message is at the top of the view. Messages restored from an earlier session count; Team and Scheduled messages do not. At your first or last message nothing moves and the status line says so.
- **Keyboard shortcuts.** **Settings → Hot Keys** has five: *Next bookmark* (default `Ctrl+Alt+Down`), *Previous bookmark* (default `Ctrl+Alt+Up`), *Open bookmarks* (default `Ctrl+Shift+B`), which opens or closes the list, *Chat Nav: next* (default `Alt+Down`) and *Chat Nav: previous* (default `Alt+Up`). The next and previous keys work while the message box has focus and do not move its caret.
- **Saved and restored with the session.** Bookmarks belong to the conversation: they are saved inside the session transcript, hidden in the Markdown, and come back with **Restore Session**. Each bookmarked message is shown in full, in its original order, under a header such as `🔖 Your bookmarks from coda-conversation-20261109-110000.md`, before the exchanges Restore Session restores in full. They come back bookmarked, so the list and Previous and Next work at once. A bookmarked message that is also one of the restored exchanges appears once, in its place among them, bookmarked. Restoring several transcripts brings back the bookmarks of all of them. **Reset Session** starts a new conversation with none, and deleting a turn removes its bookmarks.
- **No effect on the model.** Bookmarks are for you only. They never reach the model, and the restored messages are display-only, so adding, renaming or removing a bookmark never changes a request or the prompt cache.

### Driving a page or app like a real user

Codayak drives a real Chrome session (browser automation) and Windows applications (Microsoft UI Automation) so it can test the interface it changed.

**Browser and desktop testing settings.**

- **Navigation timeout seconds** — **Settings → Web Search → Browser Testing** (default 90, range 10 to 600): how long `BrowserOpen` waits for a page to load. On expiry the tool says `Error: BrowserOpen timed out after 90 s waiting for <url> (page may still be loading — call BrowserSnapshot to check)` instead of blocking the turn. Starting Chrome is capped at 60 seconds, the first-visit consent prompt for an external site waits up to 5 minutes, and `DesktopAttach` gives up after 60 seconds.
- **Chrome switches** — same section: type a Chrome command-line switch in the box. Codayak suggests known switches as you type — `--lang=en-AU`, `--window-size=1600,1000`, `--incognito`, `--disable-gpu`, `--proxy-server=`, `--user-agent=`, `--ignore-certificate-errors` and Codayak's own default switches — and any other switch can be typed in full. Choose **Add** (or press **Enter**) and the switch becomes a pill in the list. Click a pill to remove it; **Restore Defaults** puts back Codayak's default switches. `--remote-debugging-pipe` and `--user-data-dir`, without which the browser cannot be driven, always show as pills without the × and cannot be removed. A switch must start with `--`, a switch ending in `=` needs a value, and a switch already in the list is refused with a one-line message. Each change is checked when you make it; the red banner `Not saved — fix the Chrome switches (Web Search tab): …` explains anything it refuses. Changes take effect on the next test session, and the switches are not used by web search.
- **No save-password bubble.** Codayak seeds the test profile's preferences so Chrome's password manager is off from the very first launch — a login test is never interrupted by a *Save password?* prompt.
- **Local pages.** `BrowserOpen` opens a local file by path or as a `file:///C:/…` URL. A file in the repository, a reference folder or the session folder opens straight away; a file anywhere else asks first, and allowing it covers that folder for the rest of the session. **Open websites without asking** does not cover files. `about:` pages open without asking, and any other new website still asks once per session (*Allow Browser Navigation*, with **Allow** and **Refuse**; **Refuse** is the default), unless **Settings → Web Search → Open websites without asking** is on.

**Dialogs Codayak cannot see.** A native dialog raised by another process (a `MessageBox`, a file picker) is not part of the attached window, so `DesktopSnapshot` in `tree` or `screenshot` mode cannot see it. Call it with `mode` = `display`: it captures the whole monitor that holds the attached window and lists the attached process's visible top-level windows as `[w1]`, `[w2]` … labels (information only — they are not click refs). `DesktopClickAt` maps coordinates read off that display image, but it still acts only inside the attached app's own windows, so a dialog that belongs to another process can be seen and described, not clicked. A desktop session left idle for 10 minutes detaches; an app Codayak itself launched is closed then, and an app you were already running is never closed.

**Browser.** Refs from `BrowserSnapshot` are the preferred, safest way to act — they are validated against the live DOM — and the tree now sees hrefless anchors, focusable elements, `label[for]` and anything with a pointer cursor, so most widgets get one; use `BrowserClickAt` only for elements the tree genuinely cannot list, guided by a screenshot you have just taken. `BrowserHover` rests the pointer on a ref or a screenshot point without clicking so a hover menu opens, and a snapshot taken next shows it. `BrowserPress` drives keyboard-first UIs (arrow keys across a tab strip, `Escape` to close a dialog, `Tab`/`Enter` through a form). `BrowserTabs` lists and switches browser tabs when a link opens a new one, and `BrowserNavigate` is the browser's own back/forward/reload.

**Desktop.** Every desktop pointer move travels along an eased path — fast while far from the target, slowing as it arrives — in the time set by **Pointer move time milliseconds** under **Settings → Tools → Advanced**. `DesktopHover` rests the pointer on a ref or a screenshot point without clicking so a tooltip or hover menu opens; add `screenshot` = `true` to capture the tooltip in the same step, since it closes a few seconds after it opens, and a desktop screenshot now includes an open tooltip or popup window. `DesktopClick` on a ref acts on the element directly and is the safe path; `DesktopClickAt` is for controls UI Automation cannot see, aimed from a fresh `DesktopSnapshot` screenshot (when dialogs are composited below the main window, aim inside the dialog's frame) and refused outside the app's own windows. `DesktopPress` sends the same key vocabulary as the browser (`Escape` dismisses a dialog, `Control+Tab` moves between tabs); `DesktopScroll` scrolls a ref or wheel-scrolls at a point. Keys and physical clicks are only sent when the attached window is in the foreground — a minimised window is restored first, and if it still cannot be brought to the front the action is refused and nothing is sent.

**Several steps in one call.** `DesktopRunSteps` and `BrowserRunSteps` run a known sequence in a single call instead of one tool call per click, so the assistant evaluates the outcome and not every hop. Pass the steps one per line — the same words as a feature smoke script (`open`, `click`, `type`, `expect text`, `expect element`, `expect no error`) plus `press "<key>"`, `wait "<text>"`, `snapshot` and `screenshot`. Elements are named by display name, `id=<AutomationId>` or `role:name`, never by ref, so no snapshot is needed between steps. A name that matches more than one element is refused with the candidates listed, and nothing is clicked or typed; scope it with `window:'<title>' <name>` (the title of a window or dialog section in the tree) or `id=`. The run stops at the first failing step (set `stopOnFailure` to false to run them all) and reports each step as `N ✓/✗ step — outcome (ms)`, the screen tree where it stopped, a screenshot path when a step failed or a `screenshot` step ran, and the final tree. Secret, test and contact placeholders in `type` steps resolve as in `DesktopType` and `BrowserType` and are never shown. At most **Steps per run-steps call** steps run (default 60) and each step has the **Run-steps step time limit seconds** (default 15), both under **Settings → Tools → Advanced**; steps past the limit come back word for word for a second call. With nothing attached or open the call is refused and nothing runs.

**Screenshots are saved to disk (both surfaces).** Every `BrowserSnapshot` / `DesktopSnapshot` screenshot is persisted as a PNG in the session output folder — `…/Screenshots/browser_yyyyMMdd_HHmmss.png` / `desktop_….png` — as well as being shown to the model, so captures are real artefacts: the assistant can embed them in a Word manual (`CreateWordDocument` embeds by file path) or look at one again later with `ReadImage`. The tool result and the tool-activity block both carry the saved path as a clickable link (click to open it), and each capture is listed in the **Files Changed** fly-out as a `[session output]` entry with a **New File** button. Old screenshots clean themselves up: on startup (and on repo load for repo-mode captures) Codayak deletes the screenshots it saved that are older than **Settings → General → Repository Backups → Retention days** (default 7; 0 disables the sweep) — only files matching the `browser_`/`desktop_` naming are ever touched. The same sweep covers the sibling `WorkItemAttachments/` folder (`Documents/WorkItemAttachments/` in repo mode), where `ADO_GetWorkItem` / `GH_GetIssue` save the images pasted into a work item or issue as `WI{id}_{n}_{name}` / `GH{n}_{k}_{name}` — only those Coda-named files are removed, so add `Documents/Screenshots/` and `Documents/WorkItemAttachments/` to your `.gitignore` if you don't want the artefacts committed.

**Generated files are clickable everywhere.** Any file Codayak writes to the session output folder (Word documents, diagrams, images, screenshots) gets a clickable open link in chat — in tool-activity blocks and even when the assistant quotes the path in backticks — and appears in the **Files Changed** fly-out marked `[session output]`, so there is always a one-click way to open it. This works with or without a repository loaded.

**JavaScript dialogs (browser).** A page's `confirm("Are you sure?")`, `alert()`, `prompt()` or `beforeunload` prompt is a real dialog the tree snapshot cannot see. Left to itself the automation driver would silently *cancel* every one — so a Delete guarded by "Are you sure?" did nothing and nothing said so. Codayak now answers every dialog and reports it: `BrowserClick` / `BrowserClickAt` **accept** by default (OK / Leave), so the guarded action runs, and the result carries a line such as `Dialog: confirm("Are you sure?") — accepted (OK).` Pass `dialogResponse` = `dismiss` to press Cancel instead (the negative-path test — prove that cancelling changes nothing), or any other text to type it into a `prompt()` before accepting; a `prompt()` accepted without text gets its own default value. A dialog raised outside a click — an `alert()` on page load, a `beforeunload` on navigate — is accepted and reported by whichever browser tool runs next.

**Mouse buttons, modifiers and drag (both surfaces).** The four click tools accept `button` (`left` | `right` | `middle`), `clicks` (`1` | `2`) and `modifiers` (`Control`, `Shift`, `Alt`, comma-separated) — omit them for a plain click. A right-click opens a context menu (reported as a new window on the desktop; in the browser a page-rendered menu shows in the next snapshot), a double-click opens or activates an item, and Ctrl/Shift-click multi- or range-selects. `BrowserDrag` / `DesktopDrag` press the button down at one point (a ref's centre or screenshot coordinates), move through the requested number of intermediate steps and release at another — drag-and-drop, text drag-select and canvas selections. Every one of these actions is logged, any invalid argument is refused naming the accepted values, and `DesktopAttach` given a full `.exe` path always launches that file rather than attaching to a same-name process that happens to be running.

#### Debugging a web page

Five more browser tools let the assistant look inside the page it is testing. They work in the same browser session, so there is no second browser, and they load with the other browser tools.

- **BrowserConsole** — what the page wrote to the console and the errors it raised and did not catch, each with its level, text, source location and time. Capture starts before the first page loads and covers new tabs. On a local file opened from disk, messages written while the page is first loading can be missed; serve the page from a local web server, such as your dev site on `localhost`, to see them all. The assistant can ask for one level (`error` also shows uncaught errors) or only what is new since its last read.
- **BrowserNetwork** — every request the page made: method, address, status, type, how long it took, and the request and response headers. It can filter by part of the address or by status (`404`, `5xx`, or `failed` for failures only). Opening one request by its number shows both bodies: text is shown, and a picture or download is named with its type and size. The page's own document request is the page source as the server sent it.
- **BrowserGetHtml** — the page as it is now, after its scripts have run, or one element chosen by its snapshot ref or a CSS selector. A large page comes back as a short digest with a handle that `ReadFullResult` reads in full.
- **BrowserEvaluate** — runs one JavaScript expression or function in the page and returns the result. A script can read and change anything the page can, so it asks before running on a site you have not approved, with the same question as opening a new site, and then once for that site for the rest of the session. Sites on this computer never ask. It is also how the assistant reads local storage and session storage.
- **BrowserCookies** — the cookies of the current site, including HttpOnly cookies, with name, domain, path, expiry and flags.

**What is hidden.** Sensitive data is masked as it is captured, before the assistant, the conversation, the log or an export can hold it. Masking works by name and pattern plus the secrets you registered, so treat it as a safeguard rather than a guarantee:

- A header named Authorization, Proxy-Authorization, Cookie or Set-Cookie, or any header or cookie named with token, key, secret, session or auth, shows as `[masked]`; the name stays.
- Every secret you registered with `/secret`, and every password, multi-factor code and recovery code on the Testing tab, is removed wherever it appears: in addresses, headers, bodies, console lines, script results and HTML.
- The value of a JSON key, form field or address parameter named password, passwd, pwd, secret, token, access_token, refresh_token, id_token, client_secret, api_key or apikey is masked, and so is every bearer value and every JWT; the key stays.
- A cookie value is masked when the cookie is HttpOnly or its name matches the words above.

A field with an unusual name is caught only when you add it under **Extra masked names**.

**Settings.**

- **Extra masked names** — **Settings → Web Search → Browser Testing**: field names to hide in addition to the built-in list, separated by commas.
- **Console entries kept** (default 1,000, range 1 to 100,000), **Network requests kept** (default 500, range 1 to 10,000) and **Largest body kept KB** (default 256, range 1 to 102,400) — **Settings → Tools → Advanced**. When older entries are dropped or a body is cut, the result says so and names the setting to raise. The logs are emptied when the browser session closes.

### Registering credentials for UI testing — the `/secret` command

When a browser or desktop test needs a password, token or MFA code, never paste it into a normal chat message — it would enter the conversation history and be sent to the LLM provider. Register it as a **session secret** instead:

| Command | Effect |
|---|---|
| `/secret <name> <value>` | Registers (or replaces) a secret held **in memory only**. The message is intercepted before it reaches the conversation, the input box is cleared, and the confirmation shows the placeholder and the **number of characters stored** (so you can confirm nothing extra was captured) — never the value itself, which is never displayed, logged, exported, sent to the model or included in a session restore. Whitespace around the value is trimmed; spaces inside it are kept. **Several secrets can be registered in one message — put one `/secret <name> <value>` per line.** If any line in the message is not a `/secret` command the whole message is refused and nothing is registered or sent, so a stray credential on its own line can never reach the model. |
| `/secret clear` | Wipes every registered secret. |
| `/secret` | Shows the usage text. |

The assistant then types the credential as the placeholder `{{secret:<name>}}` (for example `{{secret:podium_password}}`) in a `BrowserType` or `DesktopType` call with `isSecret=true`; Codayak resolves the placeholder in-process at keystroke time and redacts the value from every log line and tool result. A value typed into a password box is treated as secret even without `isSecret` or a placeholder, in a single call and in run-steps: the result, the log and the screen tree never show it. What the assistant wrote in the tool call itself stays in the conversation, so use a placeholder for a real password. One store serves the browser tools, the desktop tools and the connection string of `ExecuteSql` — a database password is written `Password={{secret:db_password}}` and resolved for the connection only. See [Settings → Testing](#settings--testing-accounts-databases-and-contact-details). If the assistant uses a placeholder name that is not registered, the typing call is **refused** (nothing is typed) and the error names the missing placeholder and the names that are registered, so a mistyped name can never masquerade as a wrong password. Secrets last for the **chat session**: they survive the test browser closing or idling out, and are wiped on **Reset Session**, **Restore Session**, `/secret clear`, and when Codayak exits; they are never written to disk. If you did paste a real credential into chat by mistake, rotate it: the text has already left your machine.

### Settings → Testing: accounts, databases and contact details

A form that sends an SMS or an email reaches real people, so the assistant never invents a phone number or email address while it tests. Everything Codayak may use when it tests on your behalf lives on **Settings → Testing**, the tab right after **Tools**. Filling it in is optional. Every value on the tab is kept in your settings file and removed from the log, the settings audit and exports; passwords, MFA codes and connection strings are also shown masked, with an eye button to reveal them, while recovery codes are shown as plain text in their box; the assistant refers to them by placeholder and never sees them. Like **Settings → Skills**, the tab saves each change as you make it: **Add**, **Edit**, **Save**, **Remove** and **Set as Default** write to your settings file at once and the status line says so, for example *Test database 'Podi' added and saved.*

**Layout.** The tab opens with its title and a one-line description, then two sections, **Test Databases** first and **Test Accounts** second. In each section the fields come first, then the **Add**, **Edit** and **Remove** buttons, then the list.

**Test accounts.** One set of sign-in details per site. Each account has:

- **Name** — an optional label of your own.
- **Site URL** — the address of the site the account is for. A site is its host plus any port other than the default, so `http://localhost` and `http://localhost:81` are two sites. Two accounts cannot share a site.
- **Login** — an email address or a username.
- **Password** and **MFA code** — each has an eye button that shows or hides it. Login, Password and MFA code sit one under the other, in the same column as Name and Site URL.
- **Recovery codes** — one per line, in a plain box at the right edge of the form, beside Login, Password and MFA code. The box is always open and shows the codes as plain text; it is as tall as those three rows and scrolls when there are more codes than fit.

The Site URL and the Login are required; the other fields may be blank. A login is an email address or a username without an @. The list shows the columns **Name**, **Site**, **Login** and **Default**.

To add, change or remove an account:

1. Fill in the fields and select **Add**. The account joins the list and the form clears. When the Site URL or the login is missing or not valid, Codayak says what is wrong and adds nothing.
2. To change an account, select its row and select **Edit**, or double-click it. The fields fill with that account, **Add** becomes **Save** and **Cancel** appears beside it.
3. Select **Save** to write the changes back, or **Cancel** to abandon them. A changed Site URL renames the account, and a Site URL that another account already has is refused, for example *A test account for 'localhost:81' already exists. Double-click it to edit.*
4. To remove an account, select its row, select **Remove** and confirm in the *Remove Test Account* window with **Remove** or **Cancel**.
5. To choose the account that is used when no site matches the page being tested, select its row and select **Set as Default**.

The assistant types a field as a placeholder, resolved in Codayak when it types; a placeholder that is not registered is **refused** and nothing is typed:


| Placeholder | Types |
|---|---|
| `{{test:login}}`, `{{test:password}}`, `{{test:mfa}}` | That field of the account for the site you are on: the account whose site, host plus any port other than the default, matches that of the page the test browser is on; a page on `localhost:81` gets the `localhost:81` account and a page on `localhost` gets the `localhost` account. When no host matches, or no browser page is open (a desktop session has none), the default account is used. When there is no default and several accounts exist, the assistant is told which sites are registered and asked to open the site or name it; Codayak never picks between two accounts. |
| `{{test:recovery}}` | The next recovery code of that account that has not been used since Codayak started; refused when none is left. |
| `{{test:<field>:<site>}}` | The field of the account for a named site, for example `{{test:password:shop.example.com}}` or `{{test:login:localhost:81}}`; the account's **Name**, in any case, works in place of the site; `{{test:<site>:<field>}}` also works. A word after `login` that is not a registered site is an alias, as in the next row. |
| `{{test:login:<alias>}}` | An email login with a `+alias`: with `zeke@gmail.com`, `{{test:login:run1}}` types `zeke+run1@gmail.com`, which arrives in the same mailbox. A placeholder without an alias always types the plain login. |
| `{{contact:email}}`, `{{contact:email:<alias>}}` | `{{contact:email}}` types the login of the default account; `{{contact:email:<alias>}}` adds a `+alias` to that login. |

Passwords, MFA codes and recovery codes are secrets: they are typed with the same redaction as `{{secret:…}}`, and the tool result shows the placeholder, never the value. Codayak counts the recovery codes it has typed while it is open, so each `{{test:recovery}}` gives a fresh one; a code the service has accepted is used up, so remove it from the list. The tool descriptions and the standing guidance list the registered accounts by name, site and default, for example *Registered test accounts: Podium Dev (localhost:81, default), Website Dev (localhost)*, and never carry a login, password, MFA code or recovery code, so the assistant signs in with the placeholders instead of saying it has no login.

**Test databases.** A list of named connections with the columns **Name**, **Engine**, **Connection** (the connection string with the password hidden), **Without asking** and **Read-only**. The form holds:

- **Name** and **Engine**.
- **Find Databases…**, which builds the connection string for you (see *Find Databases* below).
- **Without asking** and **Read-only**, both on for a new database.
- **Connection string**, masked, with an eye button that shows or hides the whole string.

To add, change, test or remove a database:

1. Fill in the form and select **Add**. A database needs a name, an engine and a connection string. When something is missing, Codayak says what, adds nothing and leaves the form as you typed it. Otherwise the row is added and the form clears, with the engine and **Without asking** back at their defaults.
2. To change a database, select its row and select **Edit**, or double-click it. The form fills with that database, **Add** becomes **Save** and **Cancel** appears beside it.
3. Select **Save** to write the changes back, or **Cancel** to abandon them. A changed Name renames the database, and a Name that another database already has is refused with a message naming it.
4. Select **Test Connection** to try the connection string in the form, in Add mode or while editing, saved or not. With an empty form it tries the selected row. With neither, it says *Select a database or enter a connection string first.*
5. To remove a database, select its row, select **Remove** and confirm in the *Remove Test Database* window (*Remove 'name'? You can add it again later.*, with **Remove** and **Cancel**).

The result of **Test Connection** shows on the status line at the bottom of Settings while the Testing tab is open, named by the entry's name when it has one. It reports success or what to do: add `TrustServerCertificate=True;` (or `Encrypt=False;`) when the server's certificate is not trusted, use a SQL login when Windows sign-in is refused, or raise Connection Timeout when the server does not answer.

How the assistant uses a test database:

- It passes the name as `testDatabase` to `ExecuteSql` instead of an engine and a connection string. The tool description lists the names, for example *Registered test databases: Dev-Auctionator (sqlserver), Podi (mysql)*.
- A database that is free to use runs with no permission prompt however the assistant reaches it: by name, by the session handle a result returns, or by leaving the connection string out. Turning **Without asking** off takes effect on the next call.
- **Write to Repo** still decides whether it may change data.
- A connection string that connects to the same server and database as a database on the list is that database, whichever login it uses and whatever its key order, key spelling or extra options such as a connection timeout, and it follows that database's **Without asking** and **Read-only** settings. Any other database works as before, including the permission prompt.


**Read-only.** A **Read-only** tick box sits beside **Without asking** and is ticked for a new database. Codayak may only read from a read-only database: `ExecuteSql` refuses any statement that is not a read, and any `.sql` file with a batch that writes, before it connects, with *Refused: the test database 'Dev db' is read-only. Add a copy of it without Read-only to change data.* The choice is stored as `readOnly`; a database saved by an earlier version has no such key and loads as read-only until you untick it. It is separate from **Write to Repo**: a change needs the database to be read/write and **Write to Repo** to be on. The **Read-only** column shows Yes or No.

**Add as New.** To allow changes for a while, double-click the database, change the **Name**, untick **Read-only** and click **Add as New**, beside **Save** and **Cancel**. The copy is added and the original stays as it was; **Remove** the copy when you are done. **Add as New** is available only while a database is being edited and only when the Name differs from every saved name.

**Find Databases.** **Find Databases…**, to the right of **Engine**, lists the databases on a server so you do not have to type the connection string. Enter the **Server** (a host, `host,port` or `host:port`), choose **Windows authentication** (SQL Server only) or **User name and password**, tick **Trust server certificate** when the server's certificate is not trusted (SQL Server only, ticked by default) and click **Find**. Choose a database by double-clicking it or clicking **Use Database**: the connection string is filled in, and when the Name box is empty it becomes *database on host*. Nothing is added until you click **Add**. The password you type is not saved or written to the log. SQL Server, MySQL and PostgreSQL are supported; for SQLite the button opens a file picker, and for Oracle it is switched off, so enter the connection string. A server that cannot be reached, a refused sign-in or an untrusted certificate is explained in the dialog. The search waits 15 seconds by default; **Database search wait seconds**, under the list of test databases on **Settings → Testing**, changes that (3 to 120).

**Saving from chat.** When you ask, Codayak can save a test database or a test account for you with `Coda_Testing_SaveTestDatabase` and `Coda_Testing_SaveTestAccount`. Each works only when you asked for it in that turn and is refused otherwise. They follow the rules of the tab (a name or site already in use is refused; an existing entry is updated only when Codayak says it is replacing it), save at once, and the open tab shows the entry. The reply names what was saved and never the password, for example *Saved test database 'Dev db' (SQL Server, read-only).* or *Saved test account for 'localhost:81' (login andrews).* A `{{secret:name}}` placeholder is stored as written. A database saved from chat is read-only unless you ask for read/write.

**Secrets in a connection string.** A `{{secret:name}}` placeholder registered with `/secret` works in the connection string of `ExecuteSql` and of a test database. Codayak resolves it for the connection only; the permission prompt, the session handle, the log and every result show the placeholder, never the value. The file path of a `.sql` file is never touched.

**Phone numbers, email addresses and logins.** The assistant uses the registered test account for the site it is on, or the default account, through the placeholders above. When no registered value applies, it asks you for the value in the Tasks panel before typing, and it never makes up a phone number, email address or login. Codayak keeps no phone number: when a flow needs one, the assistant asks you for it. A value you give it is typed as you wrote it.

*Earlier versions.* The test email that was on **Settings → Tools → UI testing** moved to this tab. On first start Codayak copies it into a **Default** account and leaves the old setting in the file, so going back to an older version keeps it. The test phone number that was there, and the phone number older versions kept on each account, are removed from your settings file the next time it is saved. The two switches that were there, adding a +alias and limiting contact details, no longer exist; their saved values are dropped. An account saved under a name keeps that name as its **Site URL**, word for word, the first time the new version starts; replace it with the real address. The change is one way and is logged once.


The contact and test placeholders work in `BrowserType` and `DesktopType`, resolved in Codayak at keystroke time; the tool result and the log show the placeholder as written, never the number or address. A placeholder whose contact is not registered is **refused** — nothing is typed — and the message names the tab to fill in.

The assistant is also told not to invent contact details in database columns written with `ExecuteSql`; that is guidance only, and no statement is refused.

### Context protection and result limits


No single tool result can flood the model's context window, and no request — however long the tool loop — is sent if it would not fit. Every limit is **relative to the model in use** (**Settings → Tools → Advanced**), never a fixed figure:

- **Request budget (the gate).** Before every provider call — chat, Team Mode specialists, and Coordinator, Research Panel and spec-verifier workers — Codayak counts the real outgoing request (system blocks, tool definitions and history, with the provider's own token counter where one exists) against the **input token budget**: the model's context window, minus the output reservation (**Max tokens**, counted at no more than half the window). A request that is over budget is shrunk in one fixed order, the same one used whenever room is made (see **One order for making room** below); then repository and wiki maps shrink to skeletons and any single system block is capped; the recent exchanges your pruning settings keep are compacted, oldest first, only if the request could not be sent otherwise — and only then, as the last resort, the results that have just arrived and have not been read. Each of those is replaced by a note saying it was not delivered: for a tool that only reads, the note says to call it again; for a tool that changed something, it says the change ran and the current state must be read before anything else is changed, and a further change is refused until such a read succeeds. Only if the request still cannot fit is the round refused *without being sent*, with a notice such as `[Context budget exceeded — the request (N tokens) cannot be reduced below the input budget of B tokens (model window W, output reservation O). Not sent. …]` that names the settings to change. If a provider nevertheless rejects a request as too long, Codayak shrinks one more step and retries once. Every call logs `Request budget: measured N / budget M (fill P%)` to `app.log`.
- **Per-block caps.** No single system block (system-prompt text, a code map, a wiki map, attached-file text, lessons) may take more than 15 % of the window, and all blocks together stay inside the **Skeleton threshold percent** share. An oversized block is cut at a line boundary and ends `[… N more lines omitted — use the wiki/map tools]`.
- **Attached files.** A file attached to the system prompt or to a message is inlined only when it fits the **inline budget**: 10 % of the window in characters (four per token), never below 8,000 or above 400,000. A bigger file is replaced by a one-line stub — `[Filename: X — 6,752,898 chars, over the inline budget of 400,000 — not inlined. Read it in sections with RequestDocuments/ReadFileSection …]` — and the assistant reads what it needs with `RequestDocuments` or `ReadFileSection` using the file's exact path, even when the file lives outside the repository. That permission covers stubbed attachments only, lasts for the session, and is cleared by Reset and Restore. A whole attached directory switches to a browsable listing in the same way.

- **Whole, or paged with a continuation — never cut.** A tool result is delivered whole whenever the request has room for it, however large, even when that leaves the window full; there is no fixed size limit. When it does not fit, Codayak first frees just enough room — see **One order for making room** below. Only when nothing more can be freed is the result paged: the largest part that fits is delivered, followed by a footer that gives the exact call that continues it, for example `[Page 1 of ~4 — lines 1–2310 shown; continue with startLine=2311]`. A search result ends with its usual narrow-the-query line, and a tool whose result cannot be continued says so.
- **Fill trailer** — every tool result ends with one line, e.g. `[Context: 68% of 1,000,000 tokens used]`, so the model can see how full its window is and is told to prefer narrow reads past 70 %.
- **One threshold set.** After every tool round Codayak measures how full the window is and acts in three tiers, all under **Settings → Tools → Advanced**:
  - **Reclaim fill percent** (default 75, range 30–99) — the point at which tool results the model has already acted on are reclaimed (tool-result elision: each becomes a short stub). During a long tool loop, when at least **Checkpoint minimum reclaim tokens** (default 20,000, or 5 % of the window when that is more) can be freed, Codayak inserts a **checkpoint round**: for one round the model is told not to call tools — the tool definitions stay in the request, so the provider's prompt cache is preserved — and to write a short note to itself, listed under *Progress Notes* on the **Operations** page; those results are then replaced by short stubs in place, tools come back on and the *same task continues*. A checkpoint frees room in the one order below, oldest first. Results that have just arrived are never shortened by a checkpoint: they stay whole until the model has had a turn with them and its tools, and no checkpoint starts when they are the only material worth freeing. When the request is within 5 % of the budget, what compacting older exchanges would free also counts towards starting a checkpoint. Otherwise older tool results are shortened when Codayak next starts from a fresh cache, or at once when the conversation nears the context limit. The log shows `Tool-loop break [chat] round N: measured … reclaimable … — checkpoint round #1 …` and `Tool-loop checkpoint resumed …`; a long task may checkpoint several times.
  - **Hard fill percent** (default 90) — consumed results are stubbed immediately and older exchanges are compacted (context compaction, written by rule with no extra model call). During a tool loop this clears as far as a checkpoint does, below the reclaim fill.
  - **Stop fill percent** (default 95) — no further tool results are accepted that turn; the model is told to summarise what it has and finish, and you can Reset Session if needed. A turn stops only when shortening older results cannot bring the window below this point.
  - When the request budget is smaller than a tier (for example a large **Max tokens** reply), that tier acts at the highest fill the budget allows.
  - **One order for making room.** A result the request has no room for, a request over budget, a checkpoint and the tiers above all free room the same way, oldest first and only as much as needed: tool results from exchanges older than the recent ones your pruning settings keep are replaced by short notes; then those older exchanges are compacted; then the tool results of the kept recent exchanges are shortened; only then are older messages and replies cut to an excerpt, never those of the newest exchanges kept as they are; then this exchange's earlier tool results. The results that have just arrived are not touched until the model has read them. This applies to chat, to Team Mode specialists and to the Coordinator, Research Panel and spec-verifier workers. A search gathers as much as the room could be made to hold and frees nothing until its result arrives.


  The same three tiers and the request budget apply to every tool loop — chat, Team Mode specialists, Coordinator, Research Panel and spec-verifier workers — each against its own model's window. Every action is recorded in `app.log` (`Fill guard … tier=…`). Settings saved before 1.8.0 are carried over once: a customised *Tool-loop break fill* becomes the reclaim fill, otherwise a customised *Soft fill* does, and untouched defaults stay at 75.
- **Bounded section reads** — `ReadFileSection` / `RequestDocuments` return exactly the line range asked for, or **Search window lines** (default 60) on each side of the first match, on a file of any size. A read that names neither returns the whole file when it is at most 1,000 lines *and* within **Whole-file read percent** (default 2 %). Otherwise `ReadFileSection` returns the file's first page, ending with the line to continue from, and `RequestDocuments` returns its last part with a marker, so a log read for a fault shows its newest lines, ending with the exact call that reads the part before it. A range that is ≥ 80 % already visible in the conversation, or delivered by another call in the same tool round, is answered with an `ALREADY LOADED` pointer to where it is (`force:` bypasses).
- **Search results.** `SearchCodebase` and `SearchDocuments` show at most **200 matches** in detail per call; the rest are listed by file with counts and the result says `Showing 200 of 12,970 matches — narrow the query or set matchesOnly=true`. The text grows to what the request could be made to hold; when it still runs short it ends with its usual notice. The match cap is **Search matches** under **Settings → Tools → Advanced** (default 200, range 10–2,000).
- **Largest files.** `ListDirectory` with `largestFiles` ranks files by size in one call and marks each row *source*, *generated*, *vendored*, *binary* or *data*. Add `fileFilter` (for example `*.cs;*.vb;*.aspx`) to rank only those file types, or `handWrittenOnly` to leave out generated, vendored, binary and data files — so "the 4 largest source files" is a single call. Files with a source extension but machine-written content, such as database assembly scripts, data dumps and minified bundles, are marked *generated* or *data* too, and so is any file whose first lines declare it generated (an `<auto-generated>` comment, a *Web Service Reference* region, a *This code was generated by* banner), such as a WCF `Reference.cs` proxy.
  - **Adding your own library and tool names.** Codayak ships with a list of well-known web libraries, vendored script folders, database release-script folders and database-tool header phrases. To extend it for a repository, add a `[classify]` section at the end of `.codaignore` (path lines stay above it). One entry per line, `key = value` with several values separated by commas, `#` for comments: `library` (a web library name, e.g. `highcharts`), `vendored-directory` (a folder name whose `.js`/`.css` files are third-party, e.g. `ThirdParty`), `release-script-directory` (a folder-name prefix of database release scripts, e.g. `Deploy_`) and `database-tool` (a phrase a database tool writes in a script's header comment, e.g. `Flyway migration`). Values are plain names, without slashes or wildcards; a line Codayak cannot use is skipped and named in `app.log`. Changes apply on the next call.

The same guard, trailer and caps apply to Team Mode specialist tasks and to Coordinator / Research Panel / spec-verifier workers, each against its own model's window. `SearchCodebase` additionally shows long matched lines as a ±200-character window, caps context lines at 200 characters, skips minified bundles and files over 2 MB (and says how many it skipped), and — like the source-code map and `SearchDocuments` — never descends into these vendored or generated folders regardless of `.codaignore`: `.playwright`, `node_modules`, `.git`, `bin`, `obj`, `packages`, `.vs`, `dist`, `.next`, `__pycache__`, `.venv`, `venv`. (`Logs` is deliberately *not* on that list, so a debugged app's `bin/…/Logs/debug.log` stays reachable.)


---

## The Coordinator (multi-file builds)

For a build of roughly **six or more new files**, the assistant is guided to use the Coordinator (the `ExecuteMultiFileTask` tool) instead of writing files one at a time: the assistant plans a file manifest and hands it to the Coordinator, which writes each file with the signatures of the files it depends on in view.

- **The plan comes first** — the assistant supplies a file manifest (name, type, path, purpose, dependencies) before any code is written.
- **It generates the files in dependency order**, across independent worker sessions, so each file is written knowing the signatures of the ones it depends on. A dependency the manifest has no file for, or files that depend on each other, are reported in the result and the build carries on. Workers run on the [workers](#workers) with their own bounded tool loop (see **Worker max tool-call rounds** under [Tools](#tools)).
- **It retries failures** — a failed file is retried up to twice; a file that still fails is listed in the result and can be retried with `ResumeTask`.
- **It checks each phase** — after a phase that completed at least one file, Codayak runs its build, test and security check, plus the specification check when a specification was supplied; the [Trust Engine](#trust-engine-verification) also runs automatically as the **Self-verify** setting directs.
- **Large builds run as sequential phases** — the assistant makes one `ExecuteMultiFileTask` call per phase — with a cumulative manifest at `{repo}/.coda/task_manifest.json` — per-phase confidence, band and summary, open issues, and a recovery audit trail (see [Repository intelligence](#repository-intelligence)).
- **An interrupted build resumes** — `LoadTaskManifest` reads the manifest and `ResumeTask` retries failed and pending files, leaving finished ones alone.
- **Where the files land** — straight into the repository when **Write to Repo** is on (backed up and diffable like any other write); otherwise into a timestamped session folder under `MyDocuments/Codayak/Documents/`, so a large build works without a repo loaded.

---

## Learning Memory

Learning Memory keeps lessons from what broke and what fixed it on your own computer and adds the relevant ones to a request — retrieval-augmented prompting over a local store of Codayak's own lessons, not a search of your documents. It is **on by default**; the switch is **Settings → Memory → Enable Learning Memory**.

### Three ways to add a memory

- **Just type it in chat.** Send a message starting with *"remember this"*, *"please remember that…"*, *"add this as a learning"*, *"make a note that…"*, *"keep that in mind"*, *"that's worth remembering"*, or *"save to memory"*. Codayak detects the intent, distils your text into a structured memory, saves it, and confirms with the title and resolution. A message that also asks for anything else is sent to the model as you typed it, and only the part to remember is saved. The match is conservative (false positives are worse than misses here), so be explicit.
- **Settings → Memory → Create Memory.** Opens a dialog where you describe a lesson in your own words — the deliberate path for composing a longer memory at leisure. Codayak distils it (using a worker) into the same structured memory the other two routes produce.
- **Wait for Codayak to notice.** Repeated tool failures or successive build errors trigger reflection automatically — and so does the *recovery* from them (a success that follows repeated failures is where most real lessons come from), and repeated corrections from you in chat ("no, that's wrong…", a rollback), using the same repeat threshold as tool failures.

**When you tell Codayak that something it delivered is wrong.** After a turn in which Codayak changed something, a message from you that reports a fault in that work — not a new request — counts as a defect report. Reports of the same kind of fault, up to the same repeat threshold as tool failures, become a lesson about that class of mistake, so the next piece of work avoids it. This needs **Enable Learning Memory**; Codayak makes one short judgement for each message that follows a turn in which it changed something.

Every decision the memory pipeline makes is written to Codayak's own log (`app.log` — see [Log file location](#log-file-location)) as an INFO line prefixed `[funnel]` — why a memory was created, why a candidate was skipped (below the confidence floor, budget exhausted, near-duplicate merged) and which memories were injected on a turn. If the count on the Memory tab seems stuck, that is the first place to look.

When the model *tries* to write a memory and the note is **rejected** — a malformed block, a blank title or resolution, a note too short to be worth keeping, or a predicted confidence below the floor — the model is told the reason on its next turn, and the rejection is recorded as *note rejected*, with the reason, in the **Memory Activity** list (Settings → Memory) and in `app.log`. So if you ask *"why wasn't that saved?"*, the answer is the real reason rather than a guess. Memory use is never printed in the chat; the only memory message in chat is the confirmation when you ask Codayak to remember something.

### Memory works silently

Memory is **behind the scenes**. There is no *"N lessons applied"* line in chat, no memory text in exports, and the status bar never mentions memory during a normal send. Lessons go to the model only. To see what memory is doing, open **Settings → Memory → Memory Activity**: a read-only list of the events from this session, newest first, with the columns **Time**, **Event**, **Memory** (the title — hover for the full title and id), **Reason / query** (secrets redacted) and **Tokens**, and **Clear** and **Copy** buttons. It lives in memory only (cleared when Codayak restarts; the newest 500 events are kept). Events: *proactive injected*, *proactive skipped (no gap)*, *reactive injected*, *validated by outcome*, *contradicted by outcome*, *created*, *demoted*, *archived* (and *note rejected*). The same events are written to `app.log`.

### How it works

1. **Capture** via the three paths above — all feed one persistence pipeline.
2. **Embed** with a small on-device model that runs on the CPU; embedding sends nothing over the network. A lesson's text goes to your LLM provider only inside a request that uses it, and to a worker model when it is distilled, judged or merged.
3. **De-duplicate** — a new memory that closely matches an existing one merges into it; weaker overlaps are handled by the evolution pass.
4. **Retrieve** — two moments. **On send**, Codayak searches your memories by meaning *and* by keyword, combines the two into one ranking and shortlists the best matches. One short model call on a worker (the lesson arbiter) then reads your message and each shortlisted lesson and keeps only the lessons that would change what a careful assistant does for *this* message — a lesson merely on a related topic is left out — and Codayak injects **at most two** of them (`app.log`: *[funnel] proactive arbiter: shortlisted=5 applied=1 …*). If that check is switched off, takes longer than its time limit, fails or cannot be read, the score rule decides instead: the best match must clear the relevance threshold *and* beat the next candidate by a clear gap (default 0.08), otherwise nothing is injected (`app.log`: *… fell back to score rule - reason=timeout*, then *Proactive injection skipped — no candidate clears the gap (top=0.57, next=0.55)*). **At the moment of need**, when a tool call fails, a build reports errors, tests fail, or the same call is repeated with identical arguments, Codayak searches for lessons that match the *symptom* (tool name + error text + arguments, secrets redacted) and gives the model the top one or two, once per failure, before its next step. Both share a per-exchange token budget.
5. **Evolve** — a new memory similar to existing ones triggers a background memory consolidation pass on a worker that merges, supersedes or links lessons, so the store stays tidy. Each candidate is shown to the model with how it was found (its similarity, or *keyword match only*). A **merge** re-evaluates the two lessons as one: the model rewrites both into a single lesson that states the combined lesson once, with the resolution inside a limit (800 characters by default). The existing lesson keeps its place with the counters added together, the higher confidence and a fresh search vector, and the newer lesson is archived into it. A rewrite that is too long or fails its checks changes neither lesson — they are linked instead. At most one merge is applied per new lesson, a lesson the model has cited is linked rather than replaced, and lessons joined by the older stapling method are rewritten a few at a time (5 per pass by default) during the daily maintenance pass.
6. **Track outcomes** — when a lesson was injected for a failure of a tool and that tool **succeeds within the next three rounds**, the lesson is *validated by outcome*; if it fails again with the same error it is *contradicted by outcome* (repeated contradictions retire it). A memory created from a failure-then-fix cycle also records the **discovery cost** — the tokens spent between the first failure and the fix — and each validation adds that cost to an estimate kept with the memory and never shown on screen; costlier-to-discover lessons rank higher. Separately, after each exchange, every injected memory's `Used` count ticks up (it was shown — attention only). `Validated` accrues **only when the model itself cites the lesson as applied** — the injected block asks it to mark each lesson that materially shaped its answer, and Codayak reads (and strips) those markers invisibly; a cited lesson on a failed turn gets `Contradicted` instead. Confidence is recalculated from the validated and contradicted counts, so a memory that is merely shown a lot no longer inflates its own confidence.
7. **Demote** — memory is judged by what it achieves, not by how often it is shown. A memory injected three times in one session without being cited is left out for the rest of that session. A memory with 100 or more injections and under 1 % cited has its confidence lowered (by 10 % for every further 50 uncited injections, never below 0.30), and one later validation gives back 0.1. The demotion pass runs once at start-up (`Demotion pass at startup — demoted N`) and again in the daily archival job; each demotion is logged and listed as *demoted* in **Memory Activity**. The memory grid may show the old confidence until you click **Refresh**.
8. **Retire** — a memory whose `Last Seen` is older than the retention window is archived regardless of its counters, and the Memory tab's **Flagged** view surfaces memories that were repeatedly contradicted, have low confidence, or were shown ten or more times without ever being cited, for your review.

### Memory tab — what you can do

- **Browse memories** in a searchable grid. The Score column shows the hybrid-search FinalScore for the last query (or `—` for rows loaded via Refresh / Top Used / Flagged / Recent). The grid search uses the same scoring and threshold as proactive injection, so you can predict what the LLM will actually see — the only extra filter injection applies is a scope veto for memories pinned to context that actively contradicts the current session (e.g. a different provider).
- **Search** — hybrid vector + lexical across all memories; results above the configured min-score, ordered by relevance.

- **Memory Activity** — read-only log of what memory did this run (see *Memory works silently* above); **Clear** empties the list, **Copy** puts it on the clipboard.
- **Create Memory** — describe a lesson in plain English in a dialog; it is distilled into a structured memory.
- **Manual edits** — edit any memory's title, problem, symptom, resolution, tags. Confidence, counters, and timestamps stay system-managed.
- **Export** — save to JSON. A dialog titled *Include Details in Export* asks *Include file paths, session IDs and links in the export? Include them only when you share the file with someone you trust.* with **Include**, **Leave Out** and **Cancel**; **Leave Out** is the safe choice and scrubs them. Embeddings are always stripped (regenerated on import).
- **Import** — merge a file from another machine; when the file carries file paths, session IDs or links, a dialog titled *Sensitive Details Found* asks you to confirm with **Import** or **Cancel**. Duplicates merge by semantic similarity; counters reset to zero so each user's confidence reflects their own validation.
- **Reset Memory to Defaults** — returns the thresholds, the per-session limit, the lesson settings, the database size cap, retention and Auto-evolve to their defaults. It does not change **Enable Learning Memory**, it deletes no memory, and it asks first.
- **Memory health** — under *Live Counts* a one-line summary of how well memory is paying for itself: `79 active · 27 archived · 11,303 lessons given · 8.8% cited · 13 rarely cited` (active and archived memories; times a lesson was given; the share of those the model cited as applied; memories given 100 or more times and cited under 1 %, shown as rarely cited). The grid beside it adds the columns **Injected** and **Cited %** — click a header to sort by it — and the quick filters **Top Used**, **Flagged**, **Recent**, an **Archived** checkbox and a **Level** filter. The editor beside the grid has **Save**, **Archive** and **Delete**; **Re-embed All** and **Delete All** (which asks first: *Delete All Memories*, with **Delete** and **Cancel**) sit with **Create Memory**, **Export…** and **Import…** under *Memory Database Operations*.

### Tuning

| Setting | What it controls |
|---|---|
| Failure repeat threshold | Same-fingerprint failures before reflection fires (default 3; 1 to 100) |
| Build error threshold | Same, for build failures (default 3; 1 to 100) |
| Max per session | Anti-spam cap on new memories per chat session (default 8; 1 to 1,000; also enforced for memories the assistant creates) |
| Most proactive lessons | Most lessons injected on send, 1–5 (default 2). A lesson is added when the model check says it applies; when that check is not available it must clear **Proactive min score** *and* lead the next candidate by **Proactive score gap** |
| Proactive score gap | Required lead of the best on-send candidate over the next, slider 0.00–0.30 (default 0.08; 0 disables) |
| Check lessons with the model | One short model call decides which of the best-matching lessons apply to your message (default on). When it is off, too slow or cannot be read, **Proactive min score** and **Proactive score gap** decide instead |
| Lessons the model checks | How many of the best-matching lessons the model looks at, 1–10 (default 5) |
| Lesson check time limit milliseconds | Longest a send waits for that check, 500 to 15,000 (default 4,000); after that the score settings decide |
| Lesson check message characters (**Advanced**) | How much of your message the lesson check sees, start and end kept (default 4,000; 200 to 50,000) |
| Lesson check resolution characters (**Advanced**) | How much of each lesson's resolution the lesson check sees (default 240; 40 to 4,000) |
| Merged lesson length characters (**Advanced**) | Longest resolution a lesson may have after two lessons are merged; a longer rewrite is rejected and the lessons are linked (default 800; 100 to 4,000) |
| Older merged lessons rewritten per pass (**Advanced**) | Older merged lessons one maintenance pass rewrites into a single lesson (default 5; 0 to 50; 0 turns it off) |
| Inject lessons on tool failures | Moment-of-need injection on/off (default on). Errors you cannot fix with a lesson — no repository loaded, Write to Repo off, a disabled tool, provider/network errors (HTTP 5xx, timeouts), a file locked by another process — still look up lessons but never count for or against one |
| Reactive min score | Relevance floor for a lesson injected after a tool failure, slider 0.00–1.00 (default 0.45) |
| Before-tool min score | Relevance floor for a lesson added just before a tool writes a file or runs a build, slider 0.00–1.00 (default 0.60). A call that only names a file, such as a delete or a move, is never checked |
| Tool lesson min similarity | How closely a lesson's wording must match what a tool call is doing before it is added, before the call or after a failure, slider 0.00–1.00 (default 0.65). The relevance score also counts how often a lesson was used; this checks it is about the same thing |
| Other-tool lesson margin | Extra similarity a lesson needs when it was learned on a different kind of tool and a different file type from the call, slider 0.00–0.30 (default 0.08) |
| Lesson budget per exchange tokens | Most tokens of lesson text one exchange may receive, proactive and on-failure combined, 100–8000 (default 1200); a lesson that does not fit is skipped, never cut short |
| Memory creation confidence floor | Minimum confidence (0.0 to 1.0, default 0.5) a new lesson needs before it is saved. Separate from Proactive min score, which decides what is added to a message |
| Proactive min score | Lowest relevance score (0.0 to 1.0, default 0.55) a lesson needs before it is added to a message. Codayak also never adds a lesson scoring under 0.45 |
| Database size cap MB | Older, less-used memories are archived before the memory database passes this size (default 500; 1 to 1,000,000) |
| Retention days | Days after which low-confidence, unused memories become eligible for archival (default 365; 1 to 36,500) |
| Auto-create spacing seconds (**Advanced**) | Shortest gap between two automatically created memories; one inside the gap is skipped and the activity list says so (default 60; 0 to 86,400) |
| Lesson lookup wait milliseconds (**Advanced**) | Longest a send waits for the lesson search before going ahead without proactive lessons (default 250; 0 to 60,000). Not the same as **Lesson check time limit milliseconds**, which bounds the model check |
| Archive when active memories reach (**Advanced**) | Once this many memories are active the oldest, least-used ones start to be archived (default 40,000; 1 to 10,000,000) |
| Stop storing when active memories reach (**Advanced**) | No new memory is stored until archiving brings the active count back down; never below **Archive when active memories reach** (default 50,000; 1 to 10,000,000) |
| Utility boost (fixed, no setting) | Driven by the Bayesian **citation ratio** `(times_validated + 2 × p0) / (times_used + 2)` × confidence × recency, where *p0* is the share of shown lessons your own store has been cited for (kept between 2% and 50%; 50% until something has been shown): a lesson cited more often than your store's average rises, one shown often and cited less than average loses rank, and a new lesson is neutral. A memory injected 3 times in a session without a citation is suppressed for the rest of that session, and one with 100+ injections and under 1% cited is demoted (see step 7 of *How it works*). **Settings → Memory** shows *Injected* and *Cited %* columns and a *Memory health* line. Disabled for dedup/import |
| Recency decay (fixed, no setting) | About a 62-day half-life; a memory unseen for months loses most of its boost |
| Auto-evolve | Whether the background **merge / supersede / link** pass runs (via a worker) after each new memory is inserted, reconciling it against existing similar memories. On by default. Unticking still saves new memories — they just aren't reconciled. |
| Embedding model URLs (advanced) | Override the HuggingFace download URLs to mirror the model internally. *These overrides — and the model's **Download Now** button and status — live on **Settings → General → Embedding Model**, since the embedder is a shared dependency, not memory-specific.* |

### Confirming a memory will be used

1. Open the Memory tab.
2. Type something semantically related into **Search**. The Score column shows the same fused score the proactive injector uses; results above min-score are *candidates* for injection — on send only a lesson that also beats the runner-up by the score gap is injected (unless a memory's scope actively contradicts the session — e.g. it is pinned to a different provider). Nothing is shown in chat; check **Memory Activity** to see what was injected.
3. Or chat about the topic, then refresh and check whether `Used` ticked up.
4. If scores are lower than expected, drop **Proactive min score** (toward ~0.30 to inject more); if you get false positives, raise it toward 0.65.

---

## Trust Engine (verification)

<img src="docs/images/trust-engine.png" alt="" align="right" width="130">

The Trust Engine is Codayak's verification pipeline: hard quality gates plus graded aims, scored from evidence. It runs after generation and before you rely on the result, and hands back a **proof rather than an opinion**: a trust band, a 0–100 quality score across seven aims, evidenced findings with `file:line`, and a persisted report. Anything it could not examine is listed under **NOT ASSESSED** — never hidden.

### Defaults

There is no master on/off switch — the `VerifyOutput` tool is **always registered**, so asking Codayak to "verify this" or "check this against the spec" always works. What you set is how readily Codayak *starts a verification unprompted*: **Self-verify** starts at **Conservative**, so the assistant checks its own larger changes without being asked, which uses some tokens; set it to **User Prompted** and it never starts a verification on its own. **Self-verify** also governs the automatic verification that can run at the end of a turn: **User Prompted** never runs it; **Conservative** runs the full check only after a substantial change (at least **Conservative: source files changed before verifying** source files, default 5, under **Advanced**) and runs the [token-free check](#token-free-check) after a smaller one, a fixed failure included; **Standard** and **Pedantic** run it after any source change, whatever the result of its last build or test; a failure is reported by the review. The dial is your control over how often an automatic check starts at all, and so over what verification spends; see [How often each check runs](#how-often-each-check-runs).

### Tuning it

Shipped defaults: **Self-verify** Conservative, **Light** depth, **Fix and verify again automatically** on with 3 rounds and **High and above**, and a notice before any check that will use more than 250,000 tokens. Set **Settings → Trust Engine → Self-verify** to User Prompted if you want Codayak to check only when you ask, or raise it to Standard / Pedantic for more checks. A profile that saved its Self-verify choice before 1.8.0 keeps it. The SCOPE EXAMINED line of each report ends with the tokens the run used.

### The seven aims

Every check is filed under one of seven aims, and every report shows all seven as one **VALIDATION CHECKS** block, one row each, in this order. A **quality gate** is pass/fail and is never averaged — any failed gate makes the run **NOT VERIFIED** with band **Low**. A **graded** aim contributes a 0–100 score to the quality average.

| Aim | What is checked | Gate or graded |
|---|---|---|
| **Compile** | `dotnet build` of the blast-radius projects (the whole solution at Deep). When no project owns the changed files but the repository has a solution or project, that is built instead and the row says `repository build (no project owns the changed files)`. | Gate |
| **Tests** | `dotnet test` of the in-radius test projects; coverage intersected with the changed lines. When no project owns the changed files, the repository's test projects run at Balanced and Deep; at Light the row reads `not run — Light depth builds only`. | Test failures are a gate; changed-line coverage is graded (optionally a gate — see [Changed-line coverage](#changed-line-coverage)) |
| **Code style** | `dotnet format --verify-no-changes` plus the analyser warnings from the Compile build, on changed lines only, each attributed to the coding-style rule it enforces; at Balanced and Deep one judge call reviews the diff against the rules that cannot be mechanised. | Graded |
| **UI style** | Launch smoke (the built app starts and shows its window), feature smoke scripts, the UI subset of the style rules, and three layout checks over the launched window's element tree. | Launch and feature smoke are gates; the rest graded |
| **Security** | A pattern-based static security scan mapped to OWASP Top 10:2025 and CWE, which also reads configuration files (`Web.config`, `App.config`, `appsettings*.json`, `.env`) for passwords, secrets, private keys, API keys and tokens held in plain text, and reports `debug="true"` and `trace enabled="true"` in a base `Web.config` as Low — a finding names the file, the line and the key, never the value; a dependency vulnerability audit (`dotnet list package --vulnerable`, transitive packages included; for classic projects that list their packages in `packages.config`, those packages checked against NuGet's vulnerability data); at Balanced and Deep one judged review, which runs when any file in the check's coverage, changed or unchanged but using the change, is security-sensitive (when only unchanged code is, it asks whether the change makes that code unsafe). | Pattern scan and dependency audit are gates on Critical/High; the judged review is graded and never gates |
| **Spec compliance** | A requirement checklist extracted once from your specification, each item ruled on against the diff by a model acting as judge (LLM-as-judge). Only when a specification is supplied. Build and test outcomes already established by Compile and Tests in the same run are handed to the judge as verified facts, so a requirement such as 'it builds' or 'the tests pass' is judged against the real result rather than guessed from the diff (nothing is supplied when Compile or Tests did not run). | Graded (a missing requirement is a Failed graded check, not a gate) |
| **Lessons** | Learning Memory probed for lessons matching the change; at Balanced and Deep one judge call decides whether each matched lesson was respected or violated. | Graded |

**Core aims** are Compile, Tests, Security, and Spec compliance when a specification was supplied. A core aim that is *not assessed* (tool missing, offline, no test project…) caps the band at **Moderate** even when everything else is green.

### Trust bands

- **High** — the build and tests passed and no finding of Medium severity or above is open.
- **Moderate** — the gates passed but a Medium or High finding is open, a check failed, or a check that has to pass could not be assessed.
- **Low** — a gate failed, a Critical finding is open, or no check ran at all.

The 0–100 quality score is reported beside the band; it does not decide the band.

A run you cancel is reported as **INCOMPLETE**, never as a band; a verification that is due always finishes.

### What each check examines

Every check states which part of your change it examines, and Codayak gives it exactly that. Style looks at the files you changed. The checks that judge behaviour also look at the files your change can reach, changed or not, because a change in one file can make another file work differently.

| Examines | Checks |
|---|---|
| The changed files | Format and analysers, the coding-style scans, the residual style and UI style judges, the flexibility grade, lessons |
| The changed files and the blast radius | Spec compliance, spec consistency, the security pattern scan, the judged security review, reachability of changed guards, sibling completeness |
| The projects that own the radius | Build, tests and coverage, dependency audit, launch and UI smoke |

A judged check of the second kind is shown, beside the diff, the code in unchanged radius files that uses what changed — callers, overrides, implementers and consumers — with the lines around it and the declaration it sits in, and is asked whether that code now behaves differently because of the change. This code takes only what the changed files leave spare in the model's window; a radius file that does not fit is listed under NOT ASSESSED as `too large for the model`. Spec consistency reads the specification text alone. A token-free check leaves the judged checks out and runs the others over the same parts of the change. The SCOPE line gives the number of radius files examined, and Details name what each check examined.

### Depth tiers

Depth decides how far the blast radius — the files, projects and tests a change can affect, found by change impact analysis — reaches, which test projects run and which judge calls are made. Free deterministic checks (build, tests, format/analysers, security pattern scan, dependency audit, memory probe) run at every depth.

| Tier | Radius and build | LLM judges | Smoke | Notes |
|---|---|---|---|---|
| **Light** *(default)* | Changed files; builds and tests only the projects in radius. | One spec judge call over the diff, plus a spec-consistency check whose answer is kept per specification (both only when a specification is supplied). Style is mechanical only; no judged security, no lesson adjudication. | Launch smoke only when UI files or an entry point changed; feature smoke scripts never run. | Coverage percentage is reported but not judged. |
| **Balanced** | + direct dependents. | Adds the residual style judge (code and UI rules), the judged security review (when a changed file or an unchanged file that uses the change is security-sensitive), and lesson adjudication; the spec judge also receives dependency signatures of the changed files. | Launch smoke plus the feature smoke scripts whose `screens:` intersect the screens the change touched. | Coverage below the threshold raises a warning (or fails the Tests check if you make it a gate). |
| **Deep** | Whole solution built and tested; radius depth 2. | As Balanced, plus dependency signatures in the style judge and the dependents' diffs in the security judge; the Plan checker also runs. | Launch smoke plus **every** feature smoke script; integration test projects (`*.Integration*` or `[Trait("Category","Integration")]`) run — they are excluded at Light and Balanced. | Every source file is instrumented for coverage regardless of the size cap. Deep never escalates. |

### How often each check runs

Each kind of check runs as often as it is worth its cost, so Codayak checks your work often without spending tokens on every change. A verification you ask for runs every kind; a verification Codayak starts itself runs the kinds that match what has just happened.

| Kind | Checks | Runs |
|---|---|---|
| Fast checks | Compile, the security pattern scan, code style (format, analysers and the coding-style scans), the UI text check, the flexibility grade and the memory probe | Every time. They use no tokens. |
| Tests and other slow checks | Tests, the dependency audit (when a package or project file changed), launch and UI smoke | When a section of work is completed: a task list item is done, or a delegated task has finished. |
| Checks that use a model | Spec compliance and consistency, the judged security review, residual style, reachability and sibling questions, lesson adjudication | At a checkpoint, when you have no open task of Codayak's and no delegated task is running, and only when there is something new to judge. |
| Pull request review | The fresh review | Once, at the end of a batch of work. **Review each finished change like a pull request** on the Trust Engine tab, on by default, turns it off completely. |

The headline of every report says which kinds ran this time and when the others run, for example `Tests: not run — runs when a section of work is completed`. A build that compiles after changes runs the fast checks only. **Self-verify** still decides how often an automatic check starts at all, so it stays your control over what verification spends. A check you ask for runs every kind; the token-free check runs the first two.

### A check that is due always finishes

Once a check is due it runs to the end. There is no token limit on a verification or on a session, and no time limit on a whole verification. Single steps that can hang keep their own limits — a judge call, the build, the test run, the dependency audit and the format check — and the report names the setting when one is reached.

Before a verification starts, Codayak adds up what its model checks are expected to use. When the total is above **Warn above tokens** (Trust Engine → Advanced, default 250,000; 0 turns the notice off), the chat says the check will use a lot of tokens and that you can click **Cancel** to stop it. By default Codayak does not wait for an answer: the check goes on unless you cancel, so work you are not watching is not held up. Tick **Ask before a large check and wait for my answer** (Trust Engine → Advanced, off by default) to be asked instead: the check starts when you click **Run**, and does not run when you click **Cancel**. Cancel stops it cleanly with what finished listed in the report.

### Keeping large checks affordable

- A model check reads only the files its rules apply to. The code-style rules read code files, never documents, and nothing under `.coda`; source files are read before records of the work.

- A file whose content and rules are unchanged since it was last judged keeps its verdict, and the report says how many verdicts were reused (`reused 3 earlier verdicts for unchanged files`). This holds for the code-style rules, the security review, the pull request review and the other checks that judge file by file; a change to the rules, the specification, `REVIEW.md` or the chosen skills judges the file again.
- A specification verdict that passed is carried forward while the specification and the production code stay unchanged.
- A change too large for one call is checked in parts, so every changed file is checked, and the report says `Checked in N parts because the change is large.` A requirement broken in any part is not met; one that parts implement between them is settled by one more call. The **Warn above tokens** figure counts every part.
- A specification check of a whole repository too large to read in one request is also checked in parts, both in a Trust check and in `VerifyCodeQuality`. Every part is asked about the same list of requirements, a requirement counts as missing only when every part was checked and none holds it, and the report says in how many parts it was checked.
- A call that fails leaves only what depended on it not assessed, and the report lists those files with the reason.
- A check whose own instructions do not fit the model's window is reported as not assessed with the reason, and the remaining checks still run.

### The Trust report is a review

A Trust report is a code review of **what your change introduced**. The assistant presents it, recommends which items are worth fixing and why, and **offers** to fix them — it does not change code until you agree. The chat shows the report in this order:

1. **Title** — `CODAYAK TRUST REPORT — <what was verified> · <score>/100 <Verified, Partly verified, Needs attention or Not verified>`. The score is coloured by the trust band: green, amber or red. A one-line verdict follows, for example `Builds, tests pass, 2 things to fix`; when a check was not assessed it ends with `· 1 check not assessed` or `· 2 checks not assessed`. "Nothing to fix" and a score of 100 are claims about checks that ran: when the build, the tests or the package audit could not be assessed, the verdict opens with what did not run, for example `Not fully checked — the build and the package audit did not run; nothing found in what was checked`, and the score stays below 85.
2. **Cost line** — the depth used, the tokens spent, the time taken and a link to the report file.
3. **Since last run** — what was fixed, what is new, what you accepted and how many items are open (Low suggestions are counted beside it, not in it). From the second run of a session a line under it shows the trend, for example `This session: 4 runs — introduced findings 14 → 3 → 1 → 0; passed on run 4.`
4. **SCOPE** — one line: how many files changed and in which projects, how far the blast radius reaches and what the run was measured against. An automatic run covers the files changed by the exchange that started it and the earlier unchecked changed files that lie inside their blast radius, and says how many earlier changed files outside it are left out. A check you ask for covers the files changed since the last check you asked for that finished at the same or a deeper depth, whatever its verdict, and every file changed this session when there was none; a token-free check does not count as that last check. The line also gives the number of radius files examined.
5. **VALIDATION CHECKS** — the seven checks (Compile, Tests, Code style, UI style, Security, Spec compliance, Lessons), one line each: a status glyph, the outcome, the one fact that explains it and what it cost, for example `● Code style  nothing introduced · 114/114 rules ok · 1 LLM call · 22 s`. A check that did not run says `not run — <reason>`; a row never runs to a second line, so the names of known failing tests and why they are accepted are listed in **Details**. Green ● passed or nothing introduced; amber ◐ introduced findings none of them Critical or High, or a check that ran only in part; red ✖ a failed build or test, or a Critical or High finding introduced; grey ○ not assessed.
6. **Self-correction** — shown only when the assistant was asked to fix something or the limit was reached (see below).
7. **TO FIX** — grouped like a penetration-test report into **Critical**, **High**, **Medium** and **Low**. Each item names its area (the check it belongs to), the file and line, what is wrong, the fix, and **Accept · Later** links. A failed build or a regressed test is always Critical; every other item carries its own severity. Critical and High are open; Medium and Low are folded under their heading, which shows the count. Findings that share a rule are one item ("3 places"). Each level lists at most **Things to fix per level** items (default 10, under **Settings → Trust Engine → Advanced**) and says how many more the report file holds. When you press Accept or Later the item is marked `(accepted)` or `(later)` in place, without a new run.
8. **Details** — folded away: under each item's number, every finding the item stands for as `file:line — rule — what`, so you can see every place an issue occurs; then the pre-existing count, rules to tune, what was not assessed and the report file.

**The traffic light.** The colour and its word come only from the build, the tests and the findings still open. **Green — Verified:** the build and tests passed and nothing is open to fix (Low suggestions do not change it). **Amber — Needs attention:** the gates passed and at least one High or Medium finding is open (the score never falls below 60). **Amber — Partly verified:** nothing failed and nothing is open to fix, but a check that has to pass, such as the build or the tests, or the specification check when you supplied a specification, could not be assessed; the report says which, and it is never shown as green. A run whose build could not run, such as a folder with no project to build, is never partly verified, so `--fail-under partly` fails it. **Red — Not verified:** the build failed, a test regressed, another gate failed or a Critical finding is open. A known failing test you accepted in the ledger does not change the colour. What was not assessed is stated separately: the verdict line ends with `· N checks not assessed` whenever a check that had something to examine did not run, and the NOT ASSESSED section in Details says why. A row with nothing to examine, such as UI style when no UI files changed, says so on its own line and is not counted. A check that only advises and did not run does not change the colour. A finding counts as introduced only when the same check, run over the file's text **before** your change, did not find it. Before-text comes from the session's change tracker, then the newest backup, then the committed version (`git show HEAD`); findings are matched by rule, snippet and the declaration they sit in — never by line number alone — so moving or reformatting old code does not make it new. A type is new only if it is absent from the before-text. When no before-text can be found, findings are shown as pre-existing of unknown origin and never as introduced. Only introduced findings drive an aim's status and score; the pre-existing list, the rule text and the full evidence are in the report file under `.coda/verification/`.

Every `path/to/file.ext:line` in the chat report is a link: it opens the file, or the diff when you changed the file in this session, and the report-file path opens in your default editor. The chat report is limited to **Chat report length lines** (default 80, under **Settings → Trust Engine → Advanced**; 0 uses the default; accepted range 0 to 10,000). When the limit is reached the Details and then the Low and Medium items give way first, and the card says what was cut and where the full report is; Critical and High items are never cut.

### Accepting findings, the ledger and known failing tests

**A test gate fails only on a regression.** A test that passed before and fails now is a regression and fails the gate. A test that was already failing is listed by name as *known failing, unchanged by this work* and never fails the gate, never asks the model to fix it, and never appears in the headline as a problem. The baseline is the tests you accepted in the findings ledger; in a repository with no ledger yet it is the tests the previous report listed as failing.

**Findings ledger.** Each repository keeps `{repo}/.coda/verification/findings.json`. A finding is identified by its rule, file and declaration — never its line number — so it keeps its identity when code moves. After each run an open finding that is no longer reported becomes **Fixed**, a new one becomes **Open**, an **Accepted** finding stays accepted until the code it points at changes (then it reopens with a note), and a finding marked **Later** returns only when its declaration changes. Click **Accept** and give a one-line reason; the dialog will not save without one. Click **Later** to leave it for now. You can also ask in chat: the model calls `AcceptFinding` or `DeferFinding` with the key shown at the end of the item and your reason, and never accepts on its own. A test failure can be accepted the same way, for example an installer test that stays red until a signed release candidate exists. The file is shared by every Codayak working the same repository; writes are atomic and merge, and the latest decision for a finding wins.

**Answers so far.** When you accept a finding you also choose why: **Not a defect** (the check was wrong), **Intended** (the behaviour is deliberate) or **Not worth fixing**; in chat the assistant passes the same choice as the `category` of `AcceptFinding` when you give one. Each report file ends with an **ANSWERS SO FAR** section that counts, for every check, the findings fixed, the findings accepted under each answer and the findings deferred, so you can see which checks mostly produce noise. The chat report does not list it.

**Session history.** Each completed run of the session is kept with its depth, band, score, introduced findings by severity, test regressions and whether it passed, up to **Session history size** runs (default 50; accepted range 5 to 500; under **Settings → Trust Engine → Advanced**). The history shows as the trend line of the report and is cleared by **Reset Session**. The repository keeps the same number of completed checks for a later chat to reuse (see *Repeat checks and work in progress*); **Reset Session** leaves those.

**Deeper after a failed check.** With **Go one depth deeper after a failed check** ticked (the default; under **Settings → Trust Engine**, beside **Default depth**), the automatic check runs one depth deeper than your default — Light, then Balanced, then Deep — when the previous check of the session failed because it introduced a High or Critical finding, regressed a test or failed a gate. The scope line says so, for example `Deep — raised after the previous check failed`, and a clean check returns to your default. A check you ask for with a depth is never changed.

**One issue is one item.** Findings in the same method that breach related rules — a hard-coded number reported by several style rules and the limit scan, or several logging rules — are reported once, with the rules listed under the item, so changing one line no longer reports a flood of fixed and new findings.

**Rules that fire too often.** When one rule reports more places in a run than **Places per rule** (default 10), the places collapse to one line to consider — `<rule>: N places (first at file:line) — this rule may need tuning for this repository` — which is left out of the score and the things to fix. Both limits are under **Settings → Trust Engine → Advanced**.

**Automatic runs cover the latest work.** An automatic run is scoped to the files that exchange changed, and in a later round of the same self-review to the files changed since the previous round; it measures findings against the last run that came out Verified. Earlier changed files that were never verified are not in its scope: the SCOPE line says how many, and asking for a verification covers them. Findings at or above **Fix down to** go back to the assistant, within **Rounds** (see [Self-correction](#self-correction)).

**A verification you ask for covers what changed.** It covers the files edited in this conversation; when none were, it covers the uncommitted changes in your git working tree (modified, added and untracked source files, measured against the last commit), and the SCOPE line says *in the working tree (uncommitted)*. The tests that run are the ones for those files and the projects that use them. When nothing is changed anywhere, or the folder is not a git working tree, the answer says there is nothing to verify and no check runs: it never falls back to the whole repository on its own. To check a file that is already committed, change it first, or paste a document or plan as the content of the request.

**Reviewing a whole codebase.** To review, audit or grade a codebase as it stands rather than a change, ask for the whole repository, for example *review this whole codebase against this specification*. The request then covers every file in the repository, in a git working tree or not, whatever was edited in the conversation; the build and tests cover the whole solution, and the SCOPE line says *whole repository (requested)*. A review of the whole repository is checked every time you ask, and the automatic check after your edits never uses it. Nothing in it was introduced by a change, so the report words its findings as *found* and never asks the assistant to fix them; you decide what to act on.

**An automatic run is judged against your pinned work item.** While a work item is pinned (the badge beside the message box), the automatic run and the leader's verification of a delegated task use the whole work item as the specification — its description, every comment and the text of its attachments, with no length limit — and the Spec compliance row says *Pinned work item 14384 supplies the specification*. With nothing pinned the row reads *not run — no specification; pin a work item or pass one to VerifyOutput*. Because an automatic run happens in the middle of the work, a requirement you have not reached yet is not a defect: the row counts it (*0 of 154 requirements addressed so far; 0 partial*), and only a requirement the change touched and got wrong is listed under TO FIX. A `VerifyOutput` you ask for yourself still lists every missing requirement.

**When an automatic run starts.** A run starts when a turn changed source files and then a build or test passed. A turn that changed source files and ran neither a build nor a test also starts a run, and the scope line says *no build or test ran this turn*. A failed build, test run or script file does not hold the run back: the review reports the failure. A one-off SQL command that errors does not count as a failure.

**Judges answer in batches, so no answer is cut off.** A long list of requirements or style rules is split into batches sized to a share of the judge model's longest answer; an answer that cannot be read is asked for again with a stricter instruction, and only a batch that still fails is reported as not assessed. The report says what happened — *114 rules judged in 1 batch, 0 no verdict*. Three settings under **Settings → Trust Engine → Advanced**: **Judge answer share percent** (default 50; 0 to 100), **Judge retries** (default 1) and **Judge context lines** (default 3). The judges are sent the changed places with that many unchanged lines around them and the name of the procedure or method each sits in, not whole files. The specification check is the exception: a changed file that is small enough is sent complete, with its changed lines marked, so a requirement about the whole of it (a header, an ending, a count, an absence) can be judged, and a larger file is sent as its changed places with an outline of the rest. A requirement the judge cannot confirm from what it was shown is reported as not assessed (*not visible in the input*), counted as not judged and never raised as a finding. A file that only changed in white space is not sent twice. The specification check runs before the lesson check, so the lesson check is sized against what the specification check really spent, and the Spec compliance row says how many requirements were judged — *17 of 42 requirements judged*.

**Advisory logic checks.** At Balanced and Deep three further questions are put to the judge; the spec-consistency question also runs at Light when a specification is supplied, and its answer is kept per specification. They are advice, never a gate, and appear under TO FIX as items to consider:

- **Reachability** — when the change adds or alters a guard that refuses an action, can the state it protects against still be reached, and can the advice in its message be followed? A finding reads *unreachable state: …* and cites the guard lines.
- **Sibling completeness** — when the change alters one of several routines that do the same job in the same folder, do the others need the same change? It runs under **Compare changed calls with their siblings** (same **Advanced** section, off by default).
- **Spec consistency** — does the specification contradict itself, for example two requirements that cannot both hold? The answer is kept for the specification, so a repeated run does not pay for it again.

**One verification for a shared repository.** When a specialist works the leader's own repository on the leader's machine, the leader runs the verification and the specialist does not: the specialist's automatic run is skipped and its `VerifyOutput` answers *Verification is run by the leader for a shared repository.* When a delegated task that changed files delivers, the leader runs one verification (respecting your Self-verify setting) and the Team page shows `Verified by the leader — <headline>`.

### Self-correction

Codayak checks and fixes its own change before it hands the work over, whenever **Self-verify** lets the review run (**Conservative**, the default, runs it after a substantial change; **User Prompted** never runs it on its own). When an exchange that changed work ends, the Trust Engine verifies the change while the exchange is still open — the **Cancel** button stays on screen and the status line says the check is running. If it finds a failed build or test, a finding in your change at or above the level you chose, or a requirement that is not met or only partly met, Codayak sends that back to the assistant as part of the same exchange. The assistant fixes its own change, or says for each item why it is not a defect, and the check runs again. It stops when nothing qualifying is left or the rounds are used up, and the assistant's closing message is written after the last check: what was checked, what it fixed, and what is still open and why. A check that could not be done — for example the comparison with the specification, reported as *not assessed* — is said plainly and never presented as passed. Three settings on the Trust Engine tab control it:

- **Fix and verify again automatically** — on or off. On by default; it acts whenever **Self-verify** lets the review run. Every round is a fix plus a full verification; turn it off to receive the report only, with the fixes offered to you.
- **Rounds** — how many times the assistant may fix and verify the same change, from 1 to 5. Default 3: a build fix, a test fix and one more before it stops.
- **Fix down to** — the lowest severity it fixes. **High and above** (the default) fixes a failed build or test and the High and Critical findings your change introduced; **Gate failures only** fixes just a failed build or test; **Critical and gate failures** adds the Critical findings; **Medium and above** and **Low and above** include more findings, at the cost of more rounds, because each fix tends to introduce new findings of the lower levels. Findings you accepted or put off, and findings that were already in the code, are never included.

When a round is requested the result ends with a `SELF-CORRECTION REQUESTED (iteration N of M)` block that lists exactly what to fix and tells the model to verify again with the same label, the same specification and the `selfCorrectionToken` the block gives it. The report says what was iterated on: `Self-correction: iteration 1 of 3 — fixing 1 build error`, `iteration 2 of 3 — fixing 2 findings (High and above)` or, when the rounds are used up, `cap reached: 3 of 3 iterations used, 3 test regressions and 2 findings (High and above) still open`. The counts are items — the same ones the TO FIX list shows — and failed builds, regressed tests and any other failed gate are named as `build errors`, `test regressions` and `gate failures`. Findings below the level you chose, findings that were already in the code, and findings you accepted or put off are offered to you, and the assistant does not change code for them unasked. When Codayak runs the check itself the block says so and the assistant does not call `VerifyOutput`. The check follows your Self-verify setting (User Prompted never runs it unasked) and the shared-repository rule (the leader verifies, not a specialist), and a round whose verification would pass the token limits stops and says so. A settings file saved before these defaults changed moves once from the earlier defaults (self-correction off, 1 or 2 rounds, gate failures only) to the new defaults (on, 3 rounds, High and above); a value you set afterwards stays as set.

**What the cap counts.** An iteration is a re-verification that follows a request block — one the assistant calls itself, or one Codayak runs when the assistant finishes — not an independent run. The counter belongs to one **change set** (the changed files and their content): an automatic run over a different change set starts at iteration 1, and a re-verification that carries the block's token counts against the change set the block was issued for, even though the files changed while fixing. **Rounds** is clamped to between 1 and 5 at runtime whatever value is saved; when it is reached the block reads `SELF-CORRECTION CAP REACHED` and the model is told to report what is still open instead of retrying. A green verification of the same label resets its counters; **Reset Session** clears every counter.

### Escalation

At Light and Balanced a failed gate — build, tests, a Critical/High security pattern finding or a failed dependency audit, or a failed launch smoke — widens the blast radius by one step (capped at depth 2) and re-runs **only the deterministic checkers for that gate** once: the build, the tests, the pattern scan and dependency audit, or the launch smoke respectively. Judge calls are never re-run. Tests that have already run in the check are not run again: the wider radius runs only the test projects that have not run yet, and each failed test runs once more on its own. A test that fails again is a failure. A test that then passes does not fail the check, but the Tests result is a warning, the test is listed to fix, and the report says it passed only when run alone. A failure with no test name cannot be run alone and still counts. At most one escalation happens per run, the SCOPE EXAMINED line records it (`escalated: radius 0 → 1 after A5 finding (re-ran Security patterns, Dependency audit)`), and Deep never escalates because its radius is already at the ceiling. In that line A1 is Compile, A2 is Tests and A5 is Security.

### Reusing test results

Codayak keeps the results of a run of all your tests, made by `RunTests` or by a Trust check, until you close it. A later Light or Balanced check uses them while the code is unchanged. After a change it runs the tests that last failed, the tests that use the changed code and the tests that read files, and reuses the other results.

The whole test project runs when Codayak cannot tell which tests a change affects: for example after a change to a project file, a package, or a data or resource file, or to code used so widely that the affected tests are too many to name in one run. It also runs after a run that did not finish, and for test projects that use Microsoft.Testing.Platform. Deep checks, checks of the whole repository and `RunTests` always run what you ask for.

The report says how many results were reused, from which run and at what time, and how many tests ran.

### Flexibility grade

Under Code style, Codayak grades every changed class or module of a C# or VB.NET file on Butler's flexibility metric, before and after the change. The grade counts eight practices that hard-wire a class to its surroundings: mutable static state, singletons, service locators, annotations used as configuration, static methods that hide a dependency, implementation inheritance, `new` of a collaborator in a constructor, and setter injection or an object that must be initialised before use. Each practice has a severity; practices in the class half of the grade (inheritance, `new` in a constructor) are not diluted by method count, the others are.

- **A trend, not a gate.** A changed type whose grade falls by 10 points or more, or a new type that starts below 50, becomes a Medium style finding that names the practice, the line and the fix (inject the dependency, compose instead of inheriting, move construction to the composition root). A grade that rises is credited in the report. No grade ever fails a verification.
- **Types with many dependants.** A finding in a type that five or more other types depend on is reported one severity step higher; the grade itself does not change.
- **Allow-list.** Framework shapes (WPF, WinForms, ASP.NET, Entity Framework) and test fixtures (xUnit, NUnit, MSTest) are exempt, as are types registered with a DI container and composition roots such as `Program`, `App`, `*Startup`, `*Module` and `*Factory`. Add your own patterns in `{repo}/.coda/flexibility-allow.json`; they extend the shipped list. The thresholds are under **Settings → Trust Engine → Advanced**; the weights are Butler's published definition of the grade and are not set on a Settings tab.
- **Repository baseline.** On the **Operations** page, under *Repository Maps*, **Grade Flexibility** grades every class of the active repository and saves the mean to `{repo}/.coda/metrics/flexibility.json`, then shows a line such as `Flexibility 74 (Butler, rev 1) — 412 classes`. It never runs automatically. Compare grades only within the same revision.
- **Design smells.** The same Code style check also reports deep nesting, methods with several boolean parameters, scenario-specific literals (URLs, hosts and ports, absolute paths, provider model names, environment names — patterns in `{repo}/.coda/DesignSmellRules.json`), and a new type placed beside the type it replaces. Sibling-call divergence is available but off by default.

### Feature smoke scripts

A feature smoke script is a Markdown file at `{repo}/.coda/smoke/<feature>.md`. Codayak may draft one when it implements a UI feature; you edit and approve it. Balanced runs the scripts whose `screens:` list intersects the screens the change touched (a screen name is the changed UI file's name without extensions — `MainWindow.xaml.cs` ⇒ `MainWindow` — or its parent folder, e.g. `Controls`); Deep runs every script; Light runs none.

Format: a `---`-delimited front matter with a `screens:` list (block form, `[A, B]`, or `A, B`) and an optional `name:`, then numbered steps drawn from exactly six verbs:

```
---
name: Team Mode page opens and lists peers
screens:
  - TeamModePage
  - MainWindow
---
1. open Team Mode
2. expect element "Start Session"
3. click "Start Session"
4. type "Port" "41833"
5. expect text "Listening on"
6. expect no error
```

The vocabulary is `open <section> | click "<name>" | type "<name>" "<text>" | expect text "<text>" | expect element "<name>" | expect no error`. Parsing is strict: an unknown verb, a malformed argument, a missing front matter or an empty `screens:` list is reported as `<file> line N: <reason>` rather than skipped. Scripts are driven through UI Automation inside the same launch as the launch smoke — nothing launches twice — and are recorded as not run when the desktop UI service is unavailable or when you have your own `DesktopAttach` session open (the smoke never detaches it). Untick **Run feature smoke scripts** and the launch smoke still runs but no script is selected.

### Launch smoke

When a change touches UI files or a startup entry point (`App.xaml`, `Program.cs`, `Startup.cs`, a `Main`, the startup `.csproj`), the engine starts the built executable itself the way `dotnet run` would: in the project folder, with the variables, arguments and URL of the project's launch profile (a project at the repository root is started in a folder of its own, with its content root pointed at the project), waits up to 30 s for a main window (or an HTTP 200 from `/health` or the root URL for a web host), keeps it up for 10 s, asks it to close and kills it if it lingers, then scans the app's `debug.log` / `app.log` for lines written during the window. A non-zero exit, no window, or an `UnhandledException` / `DispatcherUnhandledException` / `UnobservedTaskException` / ERROR / WPF binding-error line fails the UI style gate. Two rules protect a running app: the probe **never attaches to a running instance** — if an instance of the same build (same executable path) is already running, nothing is launched and the check is **not assessed** (`an instance of this build is already running; the smoke launch never attaches to a live instance — close it or verify with a live DesktopAttach session`); a same-name process from another installation, such as the installed Codayak while its own repository is verified, does not block the launch — and a single-instance app that forwards to its running copy and exits 0 at once is likewise not assessed, never passed or failed. No startup project or no built executable is also not assessed. A finding stays the same finding from run to run: times and process numbers are kept out of it, so a finding you accepted stays accepted. When the app stops, the finding's detail says why, from the app's own output (the exception it stopped with, or its last line), with secrets masked.

### Changed-line coverage

Coverage is collected on the same test run as the Tests check, instrumenting only the blast-radius assemblies, and the coverage report is intersected with the session's diffs. Coverable lines are the ones the tool instrumented — braces, signatures and comments never count. The default threshold is **70 %** of changed lines; Light reports the figure only, Balanced and Deep raise a **Warning** below it, and ticking **Treat coverage below the threshold as a gate failure** makes it fail the Tests check instead. Source files longer than **Longest file measured lines** (default 3000; 0 removes the limit) are excluded from instrumentation at Light and Balanced and their changed lines are reported as not instrumented; **Deep ignores this cap**. Whole-repository runs (no change list) skip coverage unless **Collect coverage when no changed files are listed** is ticked; untick **Collect changed-line coverage on scoped runs** to skip it everywhere.

### Automatic verification after a build

When a turn changed source and verification was not requested, Codayak runs one automatically, scoped to that turn's own change list. A red build, test run or script deployment does not skip it: the verification reports the failure and, at or above your **Fix down to** level, it goes back to the assistant to fix. Only a script file that fails counts as a failed deployment; a one-off SQL command that errors while the assistant is investigating does not. When a turn changed work but no check runs — Self-verify is User Prompted, the leader verifies, a peer is working, or the check stopped on an error — the debug log records `Self-review not run — reason=…` and the reply says so in one line, unless User Prompted is the reason. A turn that changed no source file (only documents, for example) has nothing to review, so that case is logged only. If the session has no change list, or it holds more files than **Automatic run file limit** under **Settings → Trust Engine → Advanced** (default 100), the run steps down one depth level — Deep to Balanced, Balanced to Light — and the report header says so, for example *Automatic run scoped to Balanced: 422 changed files exceed the 100-file limit.* A verification you ask for is never stepped down. The `dotnet format` step of the code-style check has no time limit: it runs while it is working, and if it shows no activity for ten minutes it is stopped and the code-style line says so.

**Verification waits for a quiescent repository.** A verification judges the working tree, so it does not run while someone else is still changing it. While a Team Mode peer on this machine is working a delegated task in your repository, the automatic run is deferred and the chat says `Verification deferred — <peer> is working in this repository.` It runs when the task has ended; the leader's verification of the delivery covers the same files, so they are verified once. A `VerifyOutput` asked for in that time is scheduled, not refused: the assistant is told `Scheduled: verification will run when <peer> finishes task '<title>' — one report, with this specification.`, and when the peer's task ends exactly one report runs with the label, specification and depth it was asked with — in place of the leader's own verification of that delivery — and its card says `Ran now — queued at HH:mm while <peer> was working.` A second request made meanwhile replaces the first (`Scheduled (replaces the request queued at HH:mm)`), and Reset Session drops it. An automatic run also starts only when at least one changed file is source: a turn that changed only documentation, data files, images or logs does not start one.

### Dependency audit



Runs `dotnet list <target> package --vulnerable --include-transitive --format json` (text fallback on an older SDK) over the blast-radius projects, or the solution at Deep or without a change list. Any **High or Critical** advisory fails the Security gate; **Moderate or Low** advisories are warning findings; each is mapped to OWASP A03:2025 / CWE-1395 with the advisory URL as evidence. A classic project that lists its packages in `packages.config` is audited from that file: its packages are checked against NuGet's vulnerability data in one lookup, with the same severities, and a clean result says how many packages were checked (`no known vulnerabilities in 12 packages`). Package currency is not checked for these projects. Offline, NuGet unreachable, the tool missing, an un-restored project, or an audit that stops making progress (it has no time limit; one that shows no activity for ten minutes is stopped) all report **not assessed** with the reason — never a pass. The result is cached for the session by a hash of the project files, `packages.lock.json` and any `Directory.Packages.props`, so a second run over unchanged packages makes no network call.

**Package currency.** The same audit also asks `--outdated` and `--deprecated` of each target, and reports every direct package reference that is deprecated or at least **Outdated majors for a finding** (default 1) major versions behind its latest release, with the installed and latest versions and the gap. A deprecated package is Low, Medium when NuGet gives `CriticalBugs` as the reason, because deprecation alone is not a vulnerability (a package with a known vulnerability is reported with its advisory's severity); an outdated one is Medium, High from **Outdated majors for High** (default 5) major versions behind. A package behind only by minor or patch versions is reported as a Low suggestion when **Report minor and patch updates** is on, and packages pulled in by other packages are checked, as Low suggestions, when **Check transitive packages** is on; both are off by default. A latest release that is a pre-release is never a finding. A reference your change added or re-versioned in a `.csproj`, `Directory.Packages.props` or `packages.config` is introduced by the change and appears under TO FIX (for example `Stripe.net 43.10.0 referenced; latest 53.10.0 (10 major versions behind)`), where Accept records your reason and Later puts it off; a stale package that was already there is counted as pre-existing and listed in the report file. Accepting a package holds until its installed version changes. The Security row shows `N outdated · M deprecated`. These findings never fail the gate. Offline, no `dotnet`, or a currency check that stops making progress leaves the security result as it is and lists `package currency not assessed — <reason>; check the package sources are reachable and verify again` under NOT ASSESSED.

### Security scan

Every pattern finding carries its OWASP Top 10:2025 category and CWE id: hard-coded secrets ⇒ A02, embedded private keys and weak algorithms ⇒ A04, SQL/command injection and XSS ⇒ A05, path traversal and SSRF ⇒ A01, insecure deserialisation ⇒ A08, and two exception-handling categories under A10 — **Empty Catch Block** (CWE-1069) and **Swallowed Exception** (CWE-390), both advisory (Medium at most). A catch that only returns or continues is Medium when it is bare or catches `Exception`; a catch of a specific exception with a `when` filter, or with a comment saying why in its body or on the line above, is not reported, and without either it is a Low suggestion that never asks for a self-correction. A stand-alone `ProcessStartInfo.Arguments = $"…"` assignment is Medium (advisory); `Process.Start` called directly with interpolated arguments stays Critical. Findings in test projects and placeholder-looking secrets are downgraded so a deliberately vulnerable fixture never gates. The hard-coded-secrets family also reads **configuration and data files** — `.json`, `.xml`, `.config`, `.yaml`/`.yml`, `.env`, `.ini`, `.toml`, `.props`, `.targets`, `.pubxml` — matching `"key": "value"`, `key: value` and `KEY=value` shapes as well as the code shape `key = "value"`; a live-looking key in a non-test config file is Critical and fails the Security gate, `appsettings*` connection strings stay exempt, and test paths or placeholder values are informational. The code-only families (SQL, command, path, deserialisation, XSS, crypto, SSRF, exception handling) still run on source files only.

### Token-free check

Some checks send requests to a model and cost tokens: spec compliance, the residual style review, the judged security and logic reviews and lesson adjudication. The build, the tests, the pattern scan, the style and design scans, the flexibility grade, the dependency audit and the launch and UI smoke cost none. A **token-free check** runs only the second group. It spends no tokens, and each judged check it leaves out is listed as *not run — token-free check*, never as passed; when a specification was given, the verdict reads **Partly verified** because the change was not judged against it. At **Conservative**, a turn that changes fewer source files than the threshold ends with this check on its own, so a small change still gets a build and a test run. The assistant can ask for it with `checks='free'` on `VerifyOutput`, and asks for `checks='full'` only when the change has to be judged against the request or a specification. When it asks for neither, Codayak runs a judged check only when it is needed: the specification checks need a specification, and a run with a change list needs a changed source file in it; an automatic run whose exchange changed no file judges nothing.

### Repeat checks and work in progress

A check of code that has not changed since the last completed check, at the same or a lighter depth and with the same or fewer checks, does not run again. Codayak shows the earlier result with the time it finished, and a new check runs after the next change. A deeper depth or more checks still run and say they went further. This holds for the automatic check and for a check you or the assistant ask for. When Codayak cannot tell whether anything changed, it runs the check. Codayak also keeps each completed check in the repository, so the same rule holds across chats and restarts: a check you ask for in a new chat, of the same uncommitted files with the same content, the same specification and the same rules (coding-style rules, pull request review rules and ignore rules), shows the earlier result with the time it finished and the session it came from. A change to a file, the specification or a rule, or a deeper depth, runs a new check. Findings you accepted or deferred since then are applied to the earlier result, which is shown as re-graded. A stored result that cannot be read is ignored and the check runs.

**Review each finished change like a pull request** (Settings → Trust Engine, on by default) adds a review made the way a colleague reviews a pull request. At Balanced and Deep, a model that has not seen the conversation reads each changed file around its changed lines, against what the change is meant to do. It follows your own **Pull Request Review Rules** and **Coding Style Rules** (Settings → DevOps) and your most relevant review skill: it picks the skill in your skill list that best fits reviewing a pull request and, up to **Review skills** (Settings → Trust Engine → Advanced, 2 by default), the skill that best fits the changed files, and uses no skill when none fits. The skills active in your conversation play no part. Whatever you have not loaded is left out, and the check says what it was made with. Every finding names a file and line, says what is wrong and gives the fix, and the review ends with a verdict — approve, approve with suggestions or request changes — shown with the check. It is advice, not a gate. The review is made once, when your work ends: a check that only confirms fixes after a self-correction round leaves it out and says so, and while more work is coming the automatic check spends no tokens, so the review waits for the end too.

A `REVIEW.md` at the repository root is the review guide written by the people who own the code. The checks read everything in it as guidance on what matters, except the section headed **## Needs a person**, which lists paths (a folder prefix such as `Coda/installer/` or a pattern such as `*.iss`) that are reported as *Needs your review* whenever a change touches them, whatever the checks found. Findings in a path your repository's `.codaignore` excludes are left out of the report; the file is only read during a check, never created. Nothing is built in: without a `REVIEW.md`, nothing is flagged.

The specification check runs again only when something could change its result. After it passes, later checks keep that result, marked with the time it was reached, while the specification and your production code are unchanged; changes to tests, documentation and other non-source files do not count. It runs again when the specification changes, when production source or a build file changes, when the earlier check did not pass, or when you ask for the full check. Reset Session starts afresh.

While more work is coming, because a task is with a peer or Codayak has open items on the session task list that were added or changed in this message or the one before, the automatic check builds, tests and scans but spends no tokens, and lists the checks that need a model as still to run. They run once, when that work has finished, over everything changed since the last full check. You can ask for them at any time.

### Invoking verification

- **The LLM calls it** — the model invokes `VerifyOutput` after significant work ("verify the changes", "check this against the spec"). How readily it does so is set by **Self-verify** (User Prompted → Conservative → Standard → Pedantic). You can always ask for verification regardless of the dial.
- **At the end of a Coordinator phase** — the phase's own quality check runs by itself; automatic Trust Engine runs follow the **Self-verify** setting.
- **The lower-level `VerifyCodeQuality` tool** remains the whole-repository, map-based pipeline; the Trust Engine's whole-repository fallback (no session change list) uses the same path.

### Reports

Every report is a code review, laid out as described in [The Trust report is a review](#the-trust-report-is-a-review). It opens with the title, the score and a one-line verdict, then the cost line, what moved since the last run, the SCOPE line, the seven CHECKS and the TO FIX list grouped by severity. Critical and High items are always listed in full; Medium and Low are folded under a count. With **Keep a report file for every verification** on (default) the full report, with its evidence appendix, the pre-existing findings and every item the chat card left out, is written to `{repo}/.coda/verification/{yyyyMMdd_HHmmss}_{label}.txt` — plain text, diffable and searchable. A run cut short is reported as **INCOMPLETE** and a run that did not start as **SKIPPED**, never as a band.

In Team Mode, files a peer changed for a delegated task appear in the leader's **Files Changed** panel and in the leader's verification scope when the deliverable arrives, so a leader-side `VerifyOutput` on delegated work covers the peer's edits.

### Which depth, when

- **Light** — every-turn assurance during normal development. At most one spec judge call, plus a spec-consistency check whose answer is kept per specification.
- **Balanced** — before sharing work, before merging a PR, after a multi-file refactor.
- **Deep** — high-stakes deliverables, end-of-phase verification. Whole-solution build and tests plus every smoke script; don't use it for routine work.

### Settings reference

See [Settings → Trust Engine](#trust-engine) for every control on the tab.

---

## Repository intelligence

A dedicated **Settings → Code Map** tab for everything that affects how Codayak *understands* the active repo. The source-code-map skeleton threshold sits at the top because it's the foundation, followed by **Self-Hosted Models** (the compact prompt). Below those are the settings for problems the Trust Engine doesn't cover: **Working-Set Retrieval** (dependency-aware), **Tool Failures** (resilient tool dispatch) and **Coordinator Progress** (persisted Coordinator project state).

### Defaults

**Pause a tool after repeated failures** (at the top of **Tool Failures**) defaults to **off**. With it off, a tool is still paused after repeated failures, using the built-in 3 failures and 5 minutes; with it on, your **Failures before pause** and **Pause time seconds** apply. The working-set limits and **Save project state to a file** apply whether it is on or off, and so does the source-code-map threshold at the top whenever a repo is loaded.

### What this tab controls

**Working-set retrieval** (`LoadWorkingSet` tool) — the LLM calls it with a free-form intent (e.g. *"rename `IFooService` to `IFooClient` and update every implementer"*) and gets an ordered file list: embedding-matched seeds, their direct dependencies (one hop through the source-map dependency graph), optionally further transitive deps if `maxDepth` > 1, each annotated with why it was included. Cross-cutting refactors land coherent slices instead of file-by-file guessing.

**Resilient tool dispatch** — every tool call is checked before it runs (a malformed call is answered at once with a clear error instead of failing half-way), each call runs exactly once with any failure reported honestly to the model rather than silently retried, and a tool that crashes, times out or loses its connection three times in a row is paused for 5 minutes (the defaults) so one broken tool cannot stall the whole session; a tool that returns an error about its input, such as a wrong path, is not counted. Failures, refusals and rejected calls are recorded in `app.log`.

**Persisted Coordinator project state** (**Coordinator Progress**) — a multi-file build keeps its plan, per-phase verification results and open issues in `{repo}/.coda/task_manifest.json` (turn off **Save project state to a file** to keep it in memory only), so an interrupted build can be resumed and its history reviewed. The file is kept to a bounded size.

**Plan check** — on a plan-type artefact, or a Deep verification that carries plan text or an attached working set, the Trust Engine also cross-checks a proposed file list against the dependency graph, flagging files that are off-target, dependencies missing from the plan, and suspected cycles. This check spends no tokens.

### Settings reference

| Setting | Default | Purpose |
|---|---|---|
| Skeleton threshold percent | 25 | When the baseline of a send — system prompt (with the full map) plus tool schemas — would exceed this share of the model's context window, switch to skeleton + `LoadTypeDetails`. Reference maps degrade first. Range 10–100. Always applies. |
| Pause a tool after repeated failures | **Off** | When off, a tool is paused after 3 failures for 5 minutes. The working-set and project-state settings apply either way. |
| Dependency expansion (**Enabled**) | On | When off, `LoadWorkingSet` returns only the closest-matching files, whatever depth is asked for. |
| Max files | 40 | Hard cap per `LoadWorkingSet` call (runtime ceiling 200); a larger request from the model is lowered to it. |
| Max depth | 1 | Dependency hops. 0 follows no dependencies, 1 follows direct dependencies, 2 follows indirect ones. Runtime ceiling 3; a deeper request from the model is lowered to it. |
| Failures before pause | 3 | Failures in a row before a tool is paused. |
| Pause time seconds | 300 | How long a paused tool stays paused before Codayak tries it once more. |
| **Resume Paused Tools** (button) | — | Lets every paused tool run again at once, without waiting for the pause to end. Use it after you have fixed the cause. |
| Coordinator progress (**Save project state to a file**) | On | When off, the project manifest is kept in memory only and is not written to a file, so a Coordinator build cannot be resumed. |
| Compact prompt window percent | 10 | The most of a self-hosted model's context window the system prompt and tool list may fill before the conversation switches to the compact prompt (5 to 100; 100 never switches). Under **Self-Hosted Models**. |


### When to use it

- **Leave Pause a tool after repeated failures off** until a tool keeps failing; the built-in pause still protects the session.
- **Turn it on** to set your own **Failures before pause** and **Pause time seconds**, for example when a tool has failed repeatedly without the model changing tack.
- **Lower Max files to 20** if prompts feel context-bloated; set **Max depth to 0** to disable expansion while keeping the embedding-seeded selector.
- **Raise Failures before pause** if you are working against a flaky external tool.

### Audit log

- **Dispatch events:** Codayak's own log (see [Log file location](#log-file-location)).
- **Project state:** `{repo}/.coda/task_manifest.json`.
- **Working-set selections** aren't persisted; the reasoning is in each entry's inclusion-reasons.

---

## Team Mode

Team Mode is a leader and specialist setup: it turns other Codayak instances — on the same machine or across a LAN — into **tools of your main chat LLM**, each running its own tool-calling loop. One Codayak acts as the **Leader** (its repository is the authoritative one); every Codayak that joins registers as a **peer** the leader's chat model can see and delegate work to, exactly like any other tool.

Each Codayak uses its **own** LLM provider and model — Claude on one, GPT on another, Gemini on a third — and keeps its **own system prompt and tool configuration**. That's the point: set one instance up as a QA specialist and another as a senior developer, and the leader's chat model can farm each kind of work to the right peer. Sessions are peer-to-peer: there is no central server and no relay.

It's also the natural fit for **multi-repo work**: the leader develops in the main application's repository while a peer is loaded with a repository the application depends on — say, the API project the main app connects to. The leader's chat model delegates the server-side change to that peer (which works in the API repo with its own source-code map, building and testing there) while it implements the client side in the main repo — both halves of the feature land in their own repositories from one conversation.

**Telling the windows apart.** On Windows 11 the title bar of the main window is pale blue while this Codayak leads a session and pale yellow while it is a Specialist, and returns to the normal Windows title bar when the session ends. Turn it off with **Colour the title bar by Team Mode role** in **Settings → General**. Windows 10 has no per-window title bar colour, so the title bar stays as it is there and the title text still names the role.

### Peers as tools — how it operates

While you lead a session with at least one connected peer, five tools are registered to your chat LLM automatically (they disappear when the last peer leaves; each tool name carries the prefix `Coda_Team_`):

| Tool | What it does |
|---|---|
| **ListTeamPeers** | The roster: each peer's persona name and call-sign (for example `• Mia — Specialist-1 — Anthropic/… — idle`), **declared specialty**, LLM provider/model, context window, max output tokens, enabled tools, loaded repo (and whether it may write it), machine name, and whether it is idle or busy. |
| **DelegateTaskToPeer** | Farm a task out. **Asynchronous** — returns a task id immediately, so the chat model keeps working (or delegates to several peers at once). An optional role system prompt puts the peer's LLM into the right persona for the task. Each peer works one task at a time. |
| **GetPeerTaskResult** | Collect a delegated task's status or full result (blank task id lists all delegated tasks). |
| **CancelPeerTask** | Abandon a delegated task in flight; the peer stays connected. |
| **AnswerPeerQuestion** | Answers a specialist's escalated question. The question arrives as a notice in the conversation with a question id; the specialist waits up to 5 minutes for the answer, then continues on its own judgement. |

The toolbar indicator names the **port**, because several leader/specialist pairs on one machine are otherwise indistinguishable: a leader shows **Team (Port: 41833)** until a peer connects, then **👥 N peers (Port: 41833)**; a specialist shows **Team → :41833** (the leader port it dialled). The Team page's leader card reads **Listening on host:port** (the endpoint the listener actually bound), each peer row shows the peer's remote endpoint, and `ListTeamPeers` is headed `leader listening on host:port` with an `Endpoint:` line per peer. A specialist's page reads **Connected to <leader> at host:port**.

**The leader's repo is the authority.** How a peer's file work lands depends on its own setup:

- **Same machine, same repo, peer's Write to Repo ON** — the peer edits the shared working tree directly with its own tools; its deliverable carries the changed-file list, and the leader rescans its source-code map automatically so your next chat turn sees the changes. When the deliverable arrives, the files the peer reported changing are also recorded in the leader's **Files Changed** panel (Show Diff compares against the oldest backup taken since the task began — the pre-peer state) and in the leader's Trust Engine change record, so a `VerifyOutput` run on the leader covers the delegated work rather than only the leader's own edits.
- **Peer has a repo but its Write to Repo is OFF** — the peer reads its repo locally, but every file write it makes (PatchFile / CreateDocument) is sent to the **leader** and applied to the leader's repo — gated by the *leader's* Write to Repo switch.
- **Peer has no repo** — it gets a compact leader-proxied tool set (read source/search/list, patch, create, build, test) whose calls travel the encrypted session channel and execute against the leader's repo, writes again gated by the leader's Write to Repo.

A delegated task runs a **bounded tool loop** on the peer — reading code, patching files, building, and testing like any Codayak session — not a single text-only completion. The peer sees ONLY the instructions in the delegation (none of your conversation), so the chat model is told to make them self-contained.

### Peer specialties

Every peer advertises a one-line **specialty** when it connects, so the leader knows *what kind* of specialist each peer is:

- **Automatic by default** — the specialty is derived from the peer's own system prompt (its identity sentence, e.g. *"You are a senior QA engineer…"*, or its heading). Only that one condensed line is sent — never the full system prompt (product names such as `.NET` or `Node.js` do not cut the sentence short). The line is capped at 160 characters, and a prompt that is only a heading or decoration advertises *General assistant*.
- **Editable** — the **My specialty** field on the peer's own Team Mode page (visible when no session is active) overrides the auto-detected value; the auto-detected text shows as a hint beneath the field until you type your own. Changes take effect the next time the peer connects.
- **Where it shows** — the leader sees it in `ListTeamPeers`, in the Team pane's peer row, and in autonomous-mode planning, where the leader's LLM is told to *prefer* matching tasks to specialties (it's advisory — a peer is never refused out-of-specialty work).

### Personas

Every Codayak in a Team Mode session has a **persona** — a first name and a picture — so the Team pane reads *Mia* and *Emilio* rather than machine names.

- **A name per session.** Your name belongs to the conversation you are in. A new Codayak picks a random first name from a curated pool that no other running Codayak is using, so a raw machine default such as `MACHINE-user` is never shown. Saving a conversation saves the name with it, and **Restore Session** takes it back; if another running Codayak has that name by then, your session gets a new free name and the status line says so once. A conversation saved by an earlier version has no name, and your current name stays. **Reset Session** keeps your name. Joining a team, reconnecting or meeting someone with the same name never changes it. If another member already uses your name, the Leader shows you as *Mia (2)* for that session only; your own name stays *Mia*. A name or picture change on either side reaches the other at once: a peer's change shows in the Leader's roster, and the Leader's change shows in every connected peer's header and Team page.
- **Rename or re-roll.** **Settings → Team Mode → This Codayak** shows your avatar and **Name** (1–32 characters). Choose a name from the list or type your own and click **Set**, which checks that nobody on your team and no other running Codayak already uses it; **⟳** picks another free name from the pool at once. The name is saved with the conversation the next time it is saved.
- **Avatar.** By default your initials on a colour derived from your name. Clicking the avatar takes a PNG or JPG, crops it to a square and resizes it to 256 px (smaller still if it must be shrunk to travel with the invitation); right-clicking the avatar, or the **✕**, returns to initials. The picture belongs to the name, so it comes back whenever you use that name again.
- **Shown everywhere a peer appears** — the Team pane rows (`Mia (Specialist-1)` with the avatar), the page headers (`Emilio — Leader`, `Emilio — Specialist-1`), `ListTeamPeers`, a specialist's escalated question (`Mia asks: …`), the author header on a deliverable, and the link notices (`⚠ Team Mode peer link dropped (Emilio (Specialist-1)) — …`).
- **The window title.** The title bar and the taskbar entry read `Codayak`, then each part that applies, separated by ` - `: the work item's number joins the name (`Codayak WI14384`), then your role and name in a session (`Leader (Jarod)` or `Peer (Emily)`), the open repository's folder name (`Coda`), and the work item's description. For example `Codayak WI14384 - Leader (Jarod) - Coda - Fix the closing report`, `Codayak - Peer (Emily) - Coda`, or just `Codayak` when none applies. The title updates when you select or clear a repository, start or leave a session, rename your persona, or pin or clear a work item.
- **Delegate by name.** The leader's assistant can address a peer by node id, persona name, call-sign or an unambiguous part of one; an ambiguous name is refused with the matching candidates listed.

### Mid-task questions — the AskLeader relay

A specialist that hits a **genuine blocker** mid-task — a missing requirement, contradictory instructions, or a decision only the task issuer can make — no longer has to guess. During a delegated task its LLM gets an **AskLeader** tool:

1. The question travels to the leader, appears in the leader's activity feed, and the leader's own LLM attempts an answer **from the session goal and task context only** (it is instructed never to invent requirements or credentials).
2. If the leader's own LLM cannot answer within 60 seconds, or the question genuinely needs a human — credentials, business decisions, out-of-scope changes — the leader escalates it visibly in chat (*"❓ Specialist question needs you: …"*) and prompts its own assistant, which sends the answer with **AnswerPeerQuestion**. The specialist keeps waiting while that happens.
3. The specialist **never hangs**: at most 2 questions per task, and it waits up to 5 minutes for an answer. When none arrives, or when the escalation cannot be delivered at all, it proceeds on its own best judgement and records the assumption in its deliverable. An answer that arrives after that is refused as expired; send it as a follow-up task instead.

Questions are for genuine ambiguity only — the tool description forbids using it for anything discoverable from the repo or for progress reports.

### Quick start

**As Leader:**
1. Click 🤝 **Team Mode** in the activity bar.
2. Optionally type a short description shown to joining peers (no goal is required — you direct the work from the chat window).
3. Click **Start Session**. Codayak generates an invite code in a copyable box. (The **Port** field beside the button sets the TCP port the session listens on — default 41833 — and is saved as your new default when the session starts; joining peers need nothing, the port travels in the invite code. If that port is already in use, Codayak listens on the next free port after it, saying so in the status bar — `Port 41833 was busy — listening on 41834 instead (change it under Settings → Team Mode)` — without changing your saved port.)
4. Share the invite code with whoever will be a peer. It looks like `codayak://192.168.1.26:41833/?nodeId=…`; codes from earlier versions that begin `coda://` are still accepted.
5. As peers join, they appear in the **Team** pane — each with a persona name and call-sign (*Mia (Specialist-1)*, *Noor (Specialist-2)*…), machine name, the LLM vendor/model they're running, and their declared specialty — and the toolbar shows **👥 N peers (Port: NNNNN)**. The session activates itself; there is nothing further to click.
6. Go back to **Chat** and work normally. Your chat LLM now has the ListTeamPeers / DelegateTaskToPeer / GetPeerTaskResult / CancelPeerTask / AnswerPeerQuestion tools — ask it to check what peers can do and to farm work out (e.g. "delegate fixing the login defect to the dev peer while we keep testing"). Delegated-task deliverables also appear in the Team page's **Output** pane, rendered as markdown.
7. **✖ Cancel Task** interrupts in-flight work without ending the session; **⏸ Pause / Resume** pauses and resumes the team's work; **＋ New Task** (top-right) hands the whole team an autonomous goal (see below); **⏹ Stop** ends the session cleanly. The **Revision rounds** drop-down on the same strip sets how many times review findings may be sent back to an author (0 to 5, default 1).

**What the status line says.** The leader's status shows plain-language stages, never internal names: *Idle*, *Inviting peers*, *Awaiting approval*, *Active*, *Closing* and *Closed* for the session itself, and *Specialists working*, *Cross-checking each other's work*, *Authors addressing review findings* and *Reconciling contributions* for the waves of an autonomous job.

**Before anything has happened.** Until someone joins, the **Team** pane reads *No Codayaks have joined yet, so share the invite code above.* The **Output** pane reads *Results from your team appear here.* until the first result arrives, and the **Activity** pane reads *What this Codayak is doing appears here.* until the first event.

**As Specialist:**
1. Get an invite code from a Leader.
2. Click 🤝 **Team Mode** → paste the code → **Join Session**.
3. Your Codayak dials the Leader, completes the handshake, and waits. Your header shows your persona name and **call-sign** (for example *Emilio — Specialist-1*, matching the Leader's Team pane), the goal, and whose session you're in.
4. When a task arrives, the header badge shows the **role** the Leader gave you for it (with a breadcrumb of roles played), and the **Activity** feed logs what your local LLM is doing — task received, model running, streaming progress, deliverable sent.
5. Your token usage shows on the main-window context meter, the same as in chat.
6. Every task runs on the provider, model and Max tokens shown in your own toolbar — never the Leader's, and never what another Codayak saved in the shared settings — and the Activity feed names them when the task starts (*Task started on Anthropic / claude-sonnet-5-5*).
7. When you change the provider or model in your toolbar, the Leader's Team page shows it on your row straight away, and a task already running finishes on the provider and model it started with.

### Autonomous mode — give the team a whole job

The classic autonomous flow is still available: click **＋ New Task** and enter a goal. The **Revision rounds** limit (how many times review findings may be sent back to an author) is the drop-down on the leader's session strip. The Leader's own LLM then takes over:

1. **Plan** — it decomposes the goal into tasks, each with an assignee, a role (e.g. Business Analyst, Developer, Reviewer), a role system prompt it authors, and optional dependencies between tasks. Each peer's **declared specialty** is shown to the planner, which prefers matching tasks to specialists (advisory only — no peer is barred from out-of-specialty work).
2. **Dependency-ordered waves** — independent tasks run in parallel; a task that depends on another waits for it and receives the finished work as context. A reviewer is therefore never dispatched alongside the work it is meant to review.
3. **Reviews with verdicts** — review tasks must end in `VERDICT: APPROVED` or `VERDICT: CHANGES REQUIRED`. (For a plan with no sequenced review of its own, the Leader adds an automatic cross-check wave where specialists review each other's work — never their own.)
4. **Revision loop** — a CHANGES REQUIRED verdict sends the work back to its original author with every finding attached; the revised work is re-reviewed. The **Revision rounds** drop-down on the leader's session strip caps how many rounds this can go (0 to 5, default 1; 0 disables it); if the cap is hit with findings outstanding, they are flagged in the final result rather than hidden.
5. **Synthesis** — with all tasks in, the Leader reconciles the contributions into one final deliverable (a single contribution is promoted as-is, with no redundant rewrite).

A Specialist that fails (provider error, unreachable model) escalates to the Leader, its task is released, and the job advances with what the rest of the team produced — the session never hangs on one broken peer.

### Identity

Each Codayak has a stable signing key in `%APPDATA%/Coda/team-mode.key` — its identity across sessions, surviving restarts. The invite code embeds the Leader's public-key fingerprint so a Specialist can verify they're talking to the right Codayak. Every message is signed and authenticated; there's no way to spoof a peer without the matching private key.

Separately from that key, each running instance takes a **fresh session address at startup**, so several Codayaks on one machine, which share the key file, still appear to a Leader as distinct peers.

### LAN auto-discovery

**Let Codayaks on this network find me** in **Settings → Team Mode → Network** is on by default. While you lead a session, Codayak announces it on your local network, so other Codayaks on the same network (LAN) see it in their discovery list without an invite code. Codayak announces only while you lead a session. To turn it off, untick the box; you can still share the invite code.

### Token accounting

Each Codayak makes and counts its own LLM calls. During team work, the **main-window context meter** (top toolbar) updates from your instance's own LLM calls — the last call's input tokens against the model's context window, exactly as in chat. When a delegated task finishes, the meter shows the size of its last request, the tooltip shows the same Sys · Tools · Chat · Out split as a chat exchange, and the cache line adds that task to the session figures. Specialists also report token counts back to the Leader with each progress update.

### Security model

- Every message is digitally signed and its content is encrypted under a key agreed for the session, so someone on the network cannot read, change or swap a message.
- A peer can only reach the Leader's repository **through the Leader**: proxied tool calls execute on the Leader's machine, and every write-bearing one is refused outright while the Leader's **Write to Repo** is off. Reads are always allowed.
- A same-machine/same-repo peer edits the shared working tree only when **its own** user enabled Write to Repo on that instance — the same consent gate as local chat, on the machine where the writes happen. Every write is backed up to `.coda/backups/` as usual.
- The changed-file list a peer reports drives a repo-map rescan only; it grants no additional access.

### Task status, interruptions and resume

- **Every deliverable carries a status** — **Complete**, **Partial**, **Blocked** or **Failed** — plus a one-line rationale from the specialist. Both show on the deliverable row of the Team page and lead the `GetPeerTaskResult` text, so the leader (and you) never have to infer completeness from prose. The deliverable text is the specialist's final report: the notes it wrote between tool rounds stay in the specialist's own chat, and a closing line says how many were left out. When the final round has no status line or is shorter than 400 characters, the whole task text is sent instead. **Specialist final report minimum characters** under **Settings → Team Mode → Advanced** changes that length (default 400; 0 to 100,000; 0 always sends a final round that has a status line on its own). A specialist that proceeded without an answer to an `AskLeader` question cannot report Complete: the status is forced to **Partial** and the rationale names the unanswered question. The chat line that announces how a task ended carries a coloured icon, in the leader's chat and in the specialist's own chat: ✅ for Complete, ⚠️ for Partial or Blocked and ❌ for Failed. A cancelled task has no icon.
- **Failed and cancelled tasks wake the leader.** The leader's chat model is prompted automatically when a delegated task ends in anything other than Complete, so a failure never sits unread until the next chat turn.
- **Interrupted tasks are offered back, never re-run silently.** If Codayak is closed (or crashes) while delegated tasks are in flight, they are recorded as orphaned. Codayak offers a task by itself only when the peer that was doing it is connected: the *Resume Interrupted Tasks* dialog opens with that peer chosen. A peer is recognised by its name, so reopen it and use **Restore Session**, which brings back its name and its context. Until then the status line says which peer the task is waiting for. To give a task to another peer, click **↻ Resume Interrupted Tasks…** on the Team page, choose the peer under **Send to** and click **Resume selected**; **Keep as orphaned** leaves every task as it is. Ticked tasks are re-dispatched with their original brief plus a warning that the repository may already contain partial work from the earlier attempt. The dialog names where each task came from and offers only the tasks your own conversation, repository and installation sent, so another Codayak's finished task is never offered to the wrong team; a collected result is marked collected at once, and one Codayak never marks another running Codayak's tasks as interrupted. Tasks left by earlier versions are shown as *Legacy* and are not offered for resume.
- **Specialists can see.** When the specialist's model accepts images, screenshots from the UI-testing tools and images read with `ReadImage` reach it as pictures rather than text stubs. Image bytes per request are capped at 20 MB; older images are stubbed first to stay under it.

### Limitations

- LAN / same-machine only. Cross-internet needs the Specialist to reach the Leader's IP directly. On the Leader's first LAN session, allow Codayak through the standard Windows Firewall prompt (private networks is sufficient) — no other setup is needed; Specialists connect outbound and need nothing.
- Specialist-side auto-accept (no Accept/Decline prompt for invitations yet).
- After the machine sleeps or the network drops, an **already-connected** peer reconnects automatically once the transport is back — even after a long sleep: the leader continuously verifies its listening socket — the moment a peer's link drops, when a heartbeat clock gap reveals a sleep/wake, and periodically while a peer is awaiting re-admission — rebinding it and re-advertising on the LAN if the sleep killed it. A parked peer's 10-minute re-admission window restarts from the wake instant instead of being consumed mid-sleep, while a specialist that cannot reach the leader keeps retrying every 2 minutes for up to an hour after its initial five fast attempts (a system resume restarts the fast attempts immediately). On the leader, the chat shows **⚠ Team Mode peer link dropped (…)** when a peer is parked and **✔ Team Mode peer … reconnected — link restored after N s** when it returns, so you can see the drop and the recovery without opening the Team page. **If the leader's own network address changes** — switching Wi-Fi networks, tethering to a phone, docking — Codayak re-resolves the advertised address within a couple of seconds, regenerates the invite code shown on the Team page, and re-advertises it on the LAN. Already-connected peers are unaffected (a same-machine peer falls back to the loopback address and never notices), but anyone joining **afresh**, or re-pasting a saved invite code, needs the **current** code from the Team page — a copy taken before the network change points at the old address. Only if the whole reconnect schedule fails — or a session otherwise cannot be recovered — re-share the current invite code. **Stop** works from any state, including mid-reconnect.
- While the link is down the specialist's Team page says so rather than claiming a live connection: the header reads **Connection lost — reconnecting (up to 5 fast attempts)…**, then **Connection lost — retrying every 2 minutes (up to 60 minutes)**, in warning colour, and the endpoint line becomes **Last connected to <leader> at host:port** — the normal connected view returns only after a successful re-handshake (showing the address actually in use, e.g. **127.0.0.1** if a same-machine peer fell back to loopback), and a schedule that finally fails reads **Disconnected — could not reconnect to the leader**. On the leader side, a listening socket that could not be rebound shows a persistent **⚠ Listener lost — could not rebind port NNNNN…** warning instead of continuing to display *Listening on host:port*.
- Token counts are shown, but per-model USD pricing is not computed.
- Upgrading from an older Codayak: if a leader session fails with a port-reserved warning, change the Port on the Team Mode page or restart Windows once.

### Running several instances on one machine

Every instance reads and writes the same `%LOCALAPPDATA%/Coda/coda-settings.json`. A save in one instance is merged into the others live. When the change is a **setting** — an API key, a Trust Engine cap, a Team Mode port, a theme — each other window re-populates its Settings tabs (a control you are typing in, have selected or have open is left alone and is filled in as soon as you leave it) and shows **Settings updated by another Codayak instance** in the status bar, so a Trust Engine cap changed on the leader is in force on a same-machine specialist without restarting it. Writes that are only **operational state** — the system prompt text, the last-used provider and model, the toolbar's max-tokens / temperature / effort dials, recent repositories, remembered dialog folders, the update-check timestamps, a peer's node id — are merged silently: no banner, no re-populate, since nothing you configured has changed. The system prompt, provider and model are also saved at most once a second rather than on every keystroke, so a busy instance no longer causes a stream of reloads in the others. Session secrets registered with `/secret` are per instance and per chat session; see [the `/secret` command](#registering-credentials-for-ui-testing--the-secret-command).

Settings edited by an older Codayak no longer discard settings it doesn't know about; run one version at a time where possible.

---

## Image generation

The **GenerateImage** tool produces images via:
- **OpenAI** — the gpt-image family (fetched live via the model catalogue).
- **Stability AI** — Core, Ultra, SD3, SDXL.
- **xAI (Grok Imagine)** — generates new images; edits an existing one only on a model that passes the edit probe.
- **Google** — Gemini image models and Imagen generate new images; an existing one is edited only on a model that passes the edit probe.

### Let Codayak choose (the default)

Both the **provider** and each provider's **model** default to **Let Codayak choose**, meaning the choice is made for each request, by fit and cost, and never by the order of a list. This covers images, masked edits (`EditImage`) and video. Codayak keeps the facts of every model it offers: what it can do (from text, from a picture, edit, mask, an audio track), its limits (video length and resolution), a speed rating, a quality rating, and its price with the unit it is charged in. The GenerateImage, EditImage and GenerateVideo tool descriptions give the assistant one line for each model your keys offer, so the assistant can name the model that fits and say why. When it names none, Codayak chooses from the request: the model must be able to do what was asked (a starting picture, an edit a probe has verified, a mask), and of those the **cheapest model of adequate quality** is used, with speed breaking a tie. The assistant can also set **quality** to *draft* (the cheapest and fastest fit) or *final* (the best quality). A model whose price is not published is shown as *price unknown* and is never called the cheapest. Google Veo takes part only when your Google key lists a Veo model. If no model can do what was asked, the result says which need could not be met and which models lack it. Every result states the provider and model that ran and how it was chosen: *chosen for this request: <reason>*, *pinned in Settings*, or *chosen by policy: <needs> → <model>*. Pick a specific provider or model to **pin** it; a pin always overrides the assistant's choice, and when any provider has a pinned model only the pinned model is offered. The length of the model lines in a tool description is **Settings → Visual Models → Advanced → Model summary characters** (`toolFactsMaxCharacters`, default 2,400, range 200 to 20,000); when the models need more, the lines stop there and say how many were left out.

**Speech recognition.** When a speech recognition model box on **Audio Models** is left blank, Codayak chooses a model for the job from the provider's listed models and their facts: dictation and conversation need live streaming, and the Meeting Assistant also needs speaker labels. A model you type is used as typed.

The Visual Models tab keeps **provider selection and model selection separate**: the **Default Provider** section at the top holds the **Image provider** and **Video provider** drop-downs (key-filtered — only providers with a usable key are listed; the image list offers the dedicated services plus one generic **LLM Provider** entry), and the sections below it carry the **model** choices — Stability AI (own key/model/style) and **LLM Provider Models** (an **Image model** and a **Video model** drop-down, populated from the catalogue by Fetch Latest, listed as 'Provider: model-id'). 'Let Codayak choose' operates at both levels. LLM-provider models use their provider's key from the **LLM Providers** tab — Stability, a dedicated image service, is the only key field on this tab.

### Video generation

Ask for a video in chat and the assistant calls `GenerateVideo`; the result is saved as an `.mp4`. The **LLM Provider Models → Video model** drop-down lists the catalogue's video models by provider (`xAI: grok-imagine-video-1.5`, key-filtered); video uses the provider's key from the **LLM Providers** tab. **Image → video:** pass `referenceImageName` to animate a supplied image (xAI Grok Imagine or Google Veo); without it the prompt alone is used. **Length:** ask for a clip of a given length and the assistant passes `durationSeconds`; Codayak then skips any model whose published maximum is shorter, sends the length to the provider, and names it in the result line. A model that takes only fixed lengths gets the nearest one, and the result line says so; without a length the provider's default is used. **Resolution:** the quality you ask for sets it — final the highest the model offers, standard 720p, draft the lowest — and a continued clip matches the clip it continues; name a resolution such as `720p` to choose it yourself, and the result line states the one that was used. **Google Veo** is available with `provider=google` once your Google key lists a Veo model (**Fetch Latest** on **LLM Providers** brings the list in). **Long jobs** are polled, with a progress line in the activity block about every 30 seconds, and the wait grows with the video: it is **Settings → Visual Models → Generation timeout minutes** (default 15, range 1 to 240) plus 60 seconds for every second of video you ask for. A slow model waits twice as long for each second and a fast model half as long. A 3-second clip on an average model waits 18 minutes and a 15-second clip waits 30 minutes; with no length asked for, the model's longest clip is used. While a provider reports that its progress is still moving, Codayak keeps waiting past that time. If the provider is still working when the wait ends, the tool returns a **job id** and says how long it waited and why, instead of failing — call GenerateVideo or AnalyseVideo again with `jobId` to collect the result later. Codayak never resubmits the same prompt automatically after a server error or a lost connection, because each resubmission could start another job; a refusal for sending too fast is the one exception, because nothing was started. **Uploads and downloads** have no time limit: the download of a finished video, a starting image and a video sent for analysis keep going for as long as data is moving. Only when no data has moved for the **Stuck transfer seconds** time (default 300 seconds) is the transfer stopped, and a stopped download names the job id, so you collect the finished video with `jobId` without paying for it again.

**Longer than one clip.** A model makes one clip of at most its own length (15 seconds on Grok Imagine, 8 on Veo). Ask for the whole video and the assistant plans the parts: it makes the first clip, looks at its last frame with `ReadVideoFrame`, makes the next clip with `continueFrom` so it starts from that frame, and repeats. `JoinVideos` then joins the clips, with their sound, into one `.mp4`. The assistant sees each starting frame, so it writes every part from what is on screen. Frames and joins are made on your computer with nothing extra to install. A file that already exists is kept unless you allow replacing it, and a replaced file is backed up first.

**Analysing a video.** `AnalyseVideo` uploads the clip to Google Gemini and waits for Google to finish processing it, polling the same way (the tool is offered only when a Google key is configured). The wait is the **Generation timeout** plus 30 seconds for every minute of footage, so a 10-minute clip waits 20 minutes. If the clip is still processing when the wait ends, the result reads `Job google:files/… still running` — call AnalyseVideo again with the same `filePath` and `question` plus that `jobId`; the clip is never uploaded twice. Still-image generation is not polled — it returns directly.

Stability AI has its own API key on the Visual Models tab; OpenAI, xAI, and Google visual models reuse their provider's key from **Settings → LLM Providers**.

### Image-to-image

Pass `referenceImageName` with the filename of an attached image (or any image in the repo). The output is guided by the reference's composition while applying the prompt's changes.

- **`strength`** (Stability only) controls how far the result may depart from your original: `0.2`–`0.4` for a faithful touch-up, `0.6`–`0.7` (default `0.65`) for a reinterpretation that keeps the composition, `0.8`+ to treat the reference as loose inspiration.
- **Only edit-capable models are used.** Rather than a fixed list, Codayak probes each image model once to learn whether it accepts a reference image and remembers the answer for 30 days. A pinned model that cannot edit returns a clear message pointing you at Settings → Visual Models → LLM Provider Models or at Stability. A `referenceImageName` that does not match any attached or repo image is refused rather than quietly ignored.
- **The result line tells you what happened** — mode (text-to-image or image-to-image), provider, model and the reference used — so a silent fallback to plain generation can never pass as an edit.
- **The chat model reviews the result.** The generated image is attached to the next turn, so the assistant can see whether the edit matched your request and regenerate with a corrected prompt, a different strength, or the other provider if it missed.
- **It cannot upscale or denoise.** "Make it clearer" produces a *re-imagined* picture at the provider's own resolution, not a sharpened copy of your file. Your original is never modified.

### Editing a region — EditImage

`GenerateImage` with a reference re-imagines the *whole* picture, with `strength` deciding how far it drifts. When you want one thing removed or changed and **everything else left pixel-for-pixel intact** — a stray logo, garbled text in a generated background, an object in the corner — ask for a masked edit (inpainting) and the assistant calls **EditImage** instead. It takes the source image, the region to change (one or more rectangles in pixels or as fractions of the image, or a mask image you supply) and a prompt describing what should fill it; pixels outside the region are unchanged. Stability and OpenAI are supported. The source is never modified; the edited output is backed up like any other write and attached to the next turn so the model can check its own work.

### Output location


- **Write to Repo + repo loaded** → `{repo}/Documents/Images/`
- **Otherwise** → `MyDocuments/Codayak/Documents/session_{timestamp}/Images/`

Generated images are auto-registered with `.codaignore` so they don't pollute future searches.

---

## Speech (TTS, STT, Conversation Mode)

Six speech services, each independently configurable in **Settings → Audio Models**:
- **Deepgram** — Aura-2 TTS and Nova-3 STT. One key for both; the voice picker lists 52 built-in voices, 40 Aura-2 and 12 from the earlier Aura set (Deepgram has no voice-list service).
- **ElevenLabs** — TTS and STT with a wide choice of voices.
- **OpenAI** — TTS + batch STT, through the **LLM Provider Models** rows; the key is your OpenAI key from **Settings → LLM Providers**.
- **AssemblyAI** — STT (real-time speaker separation, well suited to the Meeting Assistant).
- **Azure** — TTS (style/pitch controls) + STT.
- **Google (Gemini)** — TTS + STT through the **LLM Provider Models** rows. Choose a `Google: gemini-…` speech model there and set **Text-to-speech provider** or **Speech-to-text provider** to **LLM Provider**; the key is the Google key from **Settings → LLM Providers**.

### Google (Gemini) speech

- **TTS** speaks through Gemini's `generateContent` with an audio response and one of Gemini's **30 prebuilt voices** (Kore, Puck, Fenrir, Zephyr, … — the voice list is built in, like Deepgram's). Output is 24 kHz PCM wrapped as WAV. Gemini has no speaking-rate control, so the global speed slider does not apply to it.
- **STT** sends the captured audio to Gemini as inline audio with a transcription instruction. In 1.8.0 this is **batch, not streaming**: audio is sent in ~5-second chunks, so a transcript appears a few seconds after you speak, with no speaker separation or per-word confidence. Use Deepgram for live captioning.
- **Test Voice** works for Google exactly as for the other providers.

### Status lines and voice pickers

Every **Fetch** and **Test Voice** button in **Settings → Audio Models** reports in one wording: how many voices were loaded, or `Played with <provider> voice '<id>'.`, on success; `<Provider> rejected the key (HTTP 401) — check it at <console address>.`, `<Provider> error (HTTP <code>): <short server message>` or, when no answer arrived, `<Provider> could not complete the request. Check the API key and your internet connection, then try again.` on failure. The raw server response is written to the log (`app.log`) only. The **voice dropdowns** (Deepgram, ElevenLabs, Azure, and the LLM-provider voice) are searchable: type to narrow the list (for example `GB` shows only British voices — it matches the voice id and the display name, ignoring case), press **Enter** or click to pick, **Esc** to restore the previous value. You can still type any voice id that is not in the list.

**Speaking rate** sets how fast replies are spoken, from 0.5× to 2.0×. Azure and OpenAI voices follow the whole range; ElevenLabs voices speak between 0.70× and 1.20×, and a setting outside that uses the nearest limit, on the ElevenLabs models that support speed control; Deepgram and Google voices always speak at their normal speed. A note under the slider says so for the voice you have chosen.

**Test Voice** speaks a short sentence using the key, voice, model, style and pitch currently shown in that section — even before it is saved — and changes none of your saved settings; the result appears on the status line under the button. **Fetch** on ElevenLabs and Azure loads the voices your account or region offers and **keeps the list**: the pickers fill from settings on the next start without fetching again (Azure's list can run to several hundred voices). Deepgram has no voice-list service, so its list is built in and **Fetch** checks your key with a one-sentence test. **LLM Provider Models → Voice** works the same way: **Fetch** fills the voice list for the selected voice model (OpenAI or Google) and checks that provider's key with a one-sentence test, keeping the voice you have selected; the voices are built in. Models themselves come from the **LLM Models** tab, so there is no **Fetch** beside **Voice model**.

### TTS toggle

The **🔊 TTS** checkbox on the chat toolbar. When on, the assistant's response is read aloud; Codayak injects a speech-friendly system prompt so the response stays in natural spoken English (no markdown, no code blocks), and tells the model its reply will be spoken so that even a model that would otherwise say it is text-only answers normally. How much it says is set by the **Speech verbosity** dial in **Settings → General → Response Style** — Succinct, Concise (default), Balanced, or Detailed. The assistant won't read out code or file contents aloud unless Speech verbosity is set to **Detailed**; otherwise it describes them in plain words.

**If speech fails, you still get the reply.** When synthesis or playback fails (a rejected key, an exhausted quota, a network error) the assistant's reply appears at once as ordinary text, a muted one-line note appears beneath it — for example `Speech failed: Deepgram — HTTP 401 Invalid credentials. Reply shown as text.` — and the same line shows in the status bar. **TTS** stays ticked, but Codayak stops retrying the failing provider for the rest of that reply. The note is not part of the conversation: **Copy All** and **Delete Turn** ignore it.

### STT (dictation)

The **🎙 STT** checkbox. Streaming speech-to-text: it sends microphone audio to the configured STT provider as you talk, and transcribed text appears in the message box as you speak. Edit and send normally.

**Dictation with Deepgram.** Words you dictate are kept together until you pause and are added to your message when the pause ends. If you keep talking without a pause they are added after 2.5 seconds, and any words still being kept when you switch the microphone off are added at that moment. The **Dictation language** box on **Settings → Audio Models**, under Deepgram, lists the supported languages and also accepts any Deepgram language code you type; choose `multi` to switch between languages while you speak. Text that is not shaped like a language code is refused when you choose it. Dictation produces one transcript in the order you spoke and does not separate speakers. If the connection to the speech service drops, Codayak tries once to reconnect; if that fails it turns the microphone off and tells you what happened and what to do. Dictation through AssemblyAI and Azure turns the microphone off and says so in the same way when the connection ends. Dictation through OpenAI, ElevenLabs and Google sends your speech in short pieces; when three pieces in a row fail, for example because of a wrong key or no internet connection, Codayak turns the microphone off and tells you in the same way, and one good piece starts the count again. **Failed chunks before dictation stops** under **Settings → Audio Models → Advanced** changes that number (default 3; 1 to 100). **Dictation hold milliseconds** in the same section changes the 2.5-second wait (default 2,500; 0 to 60,000; 0 adds each piece as soon as it arrives).

**Words to recognise.** Every speech recognition connection — dictation, Conversation Mode and the Meeting Assistant — is told the words you use, so they are spelt correctly: Codayak, the first name in **Names Codayak answers to**, and the names and terms you list in **Words to recognise** on **Settings → Audio Models** (comma-separated). The Meeting Assistant's **Domain terms** box edits the same list, and the meeting's participants are added for a meeting. In Conversation Mode your pause, interrupt and continue phrases are added last, except with AssemblyAI and with Deepgram models before nova-3, which advise against everyday words. Deepgram, ElevenLabs, Azure, AssemblyAI, OpenAI and Google each receive the list in their own way and up to the number of words each accepts; a model that cannot take it is noted once in the log. When speech recognition still writes one of the other names in **Names Codayak answers to**, such as Kodiak or Coda yak, your message has the first name, Codayak, instead; clear **Write the other names as the first name** if you say one of those names as an ordinary word. Meeting transcripts are never changed.

**Speech recognition models.** The **Speech recognition model** boxes on **Settings → Audio Models** are editable lists of each provider's speech recognition models. A voice model such as Deepgram's Aura is refused when you choose it, and the Meeting Assistant refuses it too, with the same message, before it connects. A model saved by an earlier version that cannot recognise speech is replaced once when Settings opens — Deepgram's by nova-3 — and the status line says what changed, so it never stops you saving another tab.

### Conversation Mode

Turn on the **Conversation Mode** switch to the right of 🔊 TTS and 🎙 STT, or tick **both** boxes, and Codayak goes hands-free. The switch ticks both boxes; turning it off clears both; clearing either box, or a speech service that stops, turns the switch off. If TTS cannot start, STT is left off and the switch stays off.
- You speak; the transcript accumulates.
- After a configurable silence (default 800 ms), which marks the end of your turn, Codayak auto-sends.
- The assistant responds; TTS speaks it.
- An interrupt word ("stop", "cancel", "that's enough", "be quiet" and the rest of **Interrupt words**) or a pause word ("wait", "hang on", "one moment" and the rest of **Pause words**) is a command, not a message. An interrupt word said on its own stops Codayak at once: the speech that is playing, the reply on its way and an automatic send that is waiting. Nothing is sent, nothing is spoken, no message appears in the chat, your draft is left as it was, the status line says *Listening* and Codayak goes back to listening. Codayak acts on the word as soon as the speech service hears it, before you finish speaking. While Codayak is speaking, working on a reply or about to send, "stop it", "stop please" and "OK stop" are commands too (the words in **Words that complete an interrupt**), and an interrupt word followed by a question — "stop, what about Brave?", "stop, why?" — stops the reply and the question is your next message. When Codayak is doing nothing, a sentence such as "stop the build" or "wait for Hannah" is sent whole as your message; an interrupt word said alone is still taken as a command, and the status line says *Listening*. You can also ask in other words: when all you say is a request to stop talking, pause or wait, Codayak says nothing, shows no reply and the status line says *Listening*, and "continue" works as after a stop. This takes a moment longer than a word in the list.
- A pause word said while a reply is being written, or while Codayak is working, stops nothing: Codayak goes quiet, the status line says *Listening*, the rest of the reply appears in the chat as it arrives, and "continue" speaks it from the start of the sentence you cut. Once the reply is complete, a pause word does the same as an interrupt word. A pause word and an interrupt word together ("wait, stop") stop the work.
- After you stop or pause Codayak, say "continue" to hear the rest of what it was saying. Codayak starts again at the beginning of the sentence you cut, the status line says *Continuing*, and nothing is sent. Any phrase in **Continue phrases** works, alone or with filler words, Codayak's name or the words in **Words that complete an interrupt** ("please continue", "OK, carry on"); with any other word it is an ordinary message ("continue with the build"). You can stop and continue as often as you like. Talk meant for someone else does not lose the reply: Codayak stays quiet, keeps it, and "continue" still works. After a pause word, Codayak answers only what clearly asks it something or uses its name, until you say "continue". The reply is no longer kept once you type a message, ask Codayak something else, reset or restore the session, or turn off Conversation Mode. A new question while a reply is paused stops the work and is answered. If you stop a reply that is still being written, "continue" is sent to the model instead.
- Spoken replies pause only where a speaker would: at the end of a sentence, or at a comma, semicolon, colon or dash in a sentence longer than **Split long sentences after characters**. One sentence follows the next without a gap. With ElevenLabs the first words play as soon as the first audio arrives.
- Codayak's own voice is removed from what the microphone hears. With **Remove Codayak's own voice from the microphone** on (the default), the microphone is read through Windows' echo cancellation, so on laptop speakers speech recognition hears you, not the reply. It applies to dictation and Conversation Mode with every speech service, from the next time the microphone starts. When Windows cannot remove it on your microphone, listening continues without it, and words that repeat what Codayak has just said are ignored for **Own voice ignored for milliseconds** instead; a headset avoids the echo entirely. The Meeting Assistant is not affected.
- Codayak stops talking the moment you start. With **Pause speech when I start talking** on (the default) and your own voice removed from the microphone, the speech pauses within a fraction of a second of your first syllable; the reply keeps arriving and is shown as before. What you said then decides. An interrupt word on its own stops the speech and the reply, and a pause word on its own quietens Codayak while the work carries on; either way nothing is sent and the status line says *Listening*. Anything else you say — one word or many, with or without Codayak's name — stops the reply and is your next message, sent as usual when you pause; "stop, why?" sends "why?", and words that run on after an interrupt word, such as "stop telling lies and try harder", are sent whole. Nothing recognised, filler words alone, or words too unsure to act on let the speech carry on from exactly where it paused. A cough or a noise pauses and resumes after **Resume after silence milliseconds**. Without echo cancellation Codayak stops only when it recognises your words.
- When you turn on 🔊 and your speaker is muted, almost silent or missing, Codayak says so in the status bar.
- Speaking while Codayak is talking stops the reply as the **Cancel** button does, without a *Response cancelled* line, and what you said becomes your next message. An interrupt word, a pause word or Codayak's name takes effect at once; when the speech has not paused for your voice, anything else needs **Barge-in minimum words**, so a start you think better of does not.
- Codayak knows a room has other people in it. Saying its name always means you are talking to it. Otherwise it answers unless what you said was clearly meant for someone else; it then shows *Ignored: this sounded like it was meant for someone else.* and, if you had interrupted a reply, finishes that reply; after an interrupt word or a pause word it waits for "continue" instead. When it is unsure, it answers.
- Speaking slowly does not lose words: speech heard before Codayak's request goes out joins your message in order, and when a message stops mid-thought Codayak shows *Waiting for you to finish…*, says nothing and keeps listening, then waits a little longer for you to pause for the rest of the session.
- Turning off 🎙 keeps the words you spoke just before, so nothing you said is lost.

Tune Conversation Mode in **Settings → Audio Models → Conversation Mode**: **Send delay milliseconds** (800), **Barge-in minimum words** (3; used only when speech is not paused for your voice), **Names Codayak answers to** (Codayak, Coda, Coda yak, Kodiak), **Write the other names as the first name** (on), **Remove Codayak's own voice from the microphone** (on), **Own voice ignored for milliseconds** (2500; 0 turns it off; used only without echo cancellation), **Pause speech when I start talking** (on), **Voice onset sensitivity decibels** (15; 3 to 40 — how much louder than the room your voice must be), **Quietest voice level decibels** (-45; -80 to -10), **Voice onset milliseconds** (60; 10 to 500), **Resume after silence milliseconds** (1,200; 200 to 10,000), **Automatic send minimum characters** (2), **Conversation min confidence** (0.5), **Filler words** (um, uh, uhm, hmm, hm, mm, ah, er, erm, oh), **Interrupt words** (stop, cancel, halt, enough, that's enough, quiet, be quiet, hush, shush, shut up), **Pause words** (wait, hang on, hold on, pause, hold it, hold up, one moment, one sec, just a sec, just a second, just a moment, just a minute, give me a sec, give me a second, give me a moment, give me a minute, give me one second; pause words in a list you saved earlier move here), **Continue phrases** (continue, carry on, go on, go ahead, keep going, resume), **Words that complete an interrupt** (it, that, this, please, now, ok, okay, then, there, talking, a second, a moment, a minute), **Words to recognise** (blank) and **Split long sentences after characters** (200; 40 to 2,000).

---

## Meeting Assistant

The 🎤 **Meeting Assistant** page sits quietly in the background during a call and turns it into three things: a **live transcript**, a curated **Insights feed**, and an end-of-meeting **summary**. It hears both sides of the call — your microphone, and everyone else through your speakers (system-loopback capture) — so no bot joins the meeting and the other participants need nothing installed. Both are streamed to your speech provider, which supplies the live transcript and the speaker labels (speaker diarisation).

A meeting flows like this:

1. **▶ Start Listening** — Codayak begins transcribing live and, on Microsoft Teams, reads the attendee list straight from the meeting window.
2. **During the call** — the transcript and Insights feed fill in as people speak; rename speakers whenever you like.
3. **Stop** — if **Record meeting for batch diarisation** is on (it is off by default and needs a Deepgram key), Codayak re-transcribes the whole meeting recording in one pass and replaces the live transcript with a noticeably cleaner, better-attributed one.
4. **Tidy up** — rename any remaining *Speaker N* voices; if you're not sure who's talking, replay that turn's audio and listen.
5. **📄 Generate Summary** — a meeting-wide brief built from the transcript exactly as you see it.

### Setting it up (Settings → Audio Models)

The Meeting Assistant is set up in two places: **Meeting type**, **Live insights** and **Domain terms** are on the Meeting Assistant page itself, and the speech and insight settings below are on **Settings → Audio Models**:

- **Speech-to-text provider** — the same STT selection used for dictation. Deepgram, AssemblyAI and Azure separate speakers in real time (recommended for meetings); OpenAI/Whisper transcribes but can't tell speakers apart.
- **Insights interval seconds** — how often the Insights feed updates (default about 45 seconds). The feed, the attendance and the final summary are written by your workers (see [Workers](#workers)), so a provider retiring a model never stops them.
- **Domain terms** (on the Meeting Assistant page, beside **Meeting type**) — your product names, acronyms and jargon (e.g. `Codayak, consignment, earthmoving`). They help the recogniser spell these words correctly, and the summary treats them as the correct spellings. Set them **before** you click **Start Listening**. This is the same list as **Words to recognise** on **Settings → Audio Models**, so dictation and Conversation Mode use it too; a list typed here in an earlier version is kept.
- **Record meeting for batch diarisation** (off by default; needs a Deepgram API key) — tick it to keep a recording of the meeting so that, when you click **Stop**, the whole recording is re-transcribed and re-diarised in one pass. Hearing the entire meeting at once produces a much cleaner, better-attributed transcript than live streaming can, and the kept recording is what makes **Replay this block** possible while you tidy up names afterwards. The recording is saved on your computer and, when you click **Stop**, sent to Deepgram for the one-pass re-transcription; the kept copy is deleted when your next meeting starts. **Prefer no recording?** Leave it off — nothing is recorded or uploaded after the meeting, the live transcript (already streamed to your speech provider) is final, and Replay isn't available.
- **Call audio device** — the playback device the other people on the call are heard on. Leave it on *Automatic* to follow the device your meeting app is playing on; choose a device by name if Codayak picks the wrong one. If no call audio is heard for 30 seconds while you are speaking, the meeting tells you and looks for the device the call is playing on. **Call audio silence seconds** under **Settings → Audio Models → Meeting Assistant → Advanced** changes that number (10 to 600).
- **Audio sample rate and other Meeting Assistant settings** — sample rate, confidence floor and utterance-end window; see the section of that name below.

### The two panes

- **Live Transcription** — the verbatim record, one line per utterance, speaker-prefixed. Speaker labels (`You`, `Speaker 1`, `Speaker 2`…) come from your speech provider's diarisation and are imperfect — see *Renaming speakers* below.
- **Live Insights** — a curated, colour-coded feed of **decisions**, **action items**, **open questions**, **risks/blockers**, **claims to verify**, and **key points**, distilled from the conversation every ~45 seconds and deduplicated so ongoing topics don't re-surface. This is *not* a re-render of the transcript — each row is a single distilled item with an owner (when known) and a timestamp, and filter chips beside the pane's title let you show just the kinds you care about.

The Insights feed is gated by the **Live insights** checkbox, which is **on by default**. Untick it for a transcript-only session — the pane stays empty (the transcript still fills), and unticking mid-meeting clears whatever it was showing. The end-of-meeting summary works either way.

### Meeting type

The **Meeting type** drop-down is a lens that changes what the Insights feed watches for and how the final summary is shaped:

| Type | Insights emphasis |
|---|---|
| **General** | Decisions, actions, questions, key points |
| **Team Standup** | Progress and especially **blockers** |
| **Interview** | The candidate's claims, strengths, gaps |
| **Sales / Client Call** | Needs, pain points, objections, buying signals |
| **One-on-One** | Feedback, commitments, wellbeing signals |
| **Brainstorm** | Every distinct idea and theme (captured generously) |

The type also shapes the final summary (a standup leads with blockers, an interview ends with a hire recommendation, etc.). You can change it mid-meeting; the next analysis pass picks it up. Your choice is remembered across restarts.

### Transcription accuracy and the roster

- **The attendee roster builds itself.** On Microsoft Teams, Codayak reads the call's participant tiles and active-speaker signal, so attendees are identified automatically and lines are attributed to whoever is actually speaking; on other platforms Codayak runs diarisation-only and says so. Every name you assign via **Rename speaker** is folded into the roster and treated as ground truth for the summary's attribution.
- **You are identified automatically.** Your microphone is a separate audio channel, so everything on it is yours by definition; on Teams, Codayak also reads your own tile to put your real name on those lines without any setup — and while you're **muted in the meeting client**, anything your mic picks up (typing, room chatter) is excluded as non-meeting audio.
- **Codayak never guesses a name.** A meeting-client name is attached to a voice only when the evidence is conclusive; anything uncertain stays an honest *Speaker N* for you to name. Renaming a *Speaker N* takes a click — untangling a confidently wrong guess doesn't.

### Renaming speakers

Streaming diarisation is imperfect — it can split one person across labels or merge two people. Once a speaker has been heard, a **Rename speaker** row appears with a button per speaker; click one, type the real name, and every transcript line for that speaker is relabelled for the rest of the meeting. **Naming two speakers the same merges them into one person** — so if diarisation split one real person across two labels, giving both the same name collapses them and the duplicate button disappears.

**Correcting individual turns** — right-click a transcript turn for surgical fixes: **👤 Rename speaker…** reassigns that turn (and the following lines from the same voice) to the right person, with a pick list of **every attendee the meeting client saw** plus free-text entry for anyone else; a turn still carrying a machine label (*Speaker N*) renames the whole cluster, exactly like the rename-bar buttons. **🔊 Replay this block** (available after Stop, once batch processing has run) plays back that turn's audio so you can *hear* who is speaking before renaming — the meeting recording is kept on your machine for exactly this purpose and deleted when your next meeting starts. If your Windows output device is muted, replay would be silent — Codayak appends **Output Muted** in red to the replay status on the meeting status line, and the status bar (bottom left) shows **Replaying…** during replay with **Output Muted** appended when the device is muted; unmute the device in Windows and replay again. **📋 Copy transcript** puts the full transcript on the clipboard. Codayak warns before a rename that would relabel most of the meeting (a suspected merged cluster) in a dialog titled *Possible Merged Speaker Cluster*, with **Continue** and **Cancel**, and recommends per-turn reassignment instead.

### Audio sample rate and other Meeting Assistant settings

**Settings → Audio Models → Meeting Assistant → Audio sample rate** sets the rate the mic and system audio are resampled to before transcription. A higher rate preserves more consonant detail (better word accuracy) at the cost of more bandwidth: **24 kHz** (default) balances the two and halves typical 48 kHz system audio cleanly; **16 kHz** is the leaner telephony rate; **48 kHz** sends system audio at its native rate. Most users can leave it at 24 kHz. The rate is fixed when you click **Start Listening**, so change it before a meeting.

Your workers write the live insights (see [Workers](#workers)); the same section sets how often they refresh (**Insights interval seconds**, 45 by default). It also holds the other fine-tuning settings: **Meeting min confidence** (0.0 to 1.0, default 0.0; drops utterances the recogniser is not sure about), **Utterance end milliseconds** (500 to 5,000, default 1,000; how long a pause closes an utterance), and **Save transcript as it is captured** (on by default). **Record meeting for batch diarisation** (off by default) — the after-meeting reprocessing pass and its kept recording — is covered under *Setting it up* above.

**Settings → Audio Models → Meeting Assistant → Advanced** holds nine more limits. A value outside a box's range is not saved and the box shows the saved value again.

| Label | What it does | Default | Range |
|---|---|---|---|
| **Unanalysed speech kept minutes** | How many minutes of speech are kept for the next insight pass when a pass fails; older speech is dropped and the log says how much | 5 | 1–1,440 |
| **Earlier insights per pass** | The most insights already produced that each insight pass is told about | 40 | 1–500 |
| **Earlier insights size characters** | The most characters of already produced insights each insight pass is told about | 3,000 | 200–50,000 |
| **Earlier transcript characters** | How many characters of earlier transcript each insight pass receives so references in the new speech can be understood | 600 | 100–50,000 |
| **Insight reply size tokens** | The reply size of each insight pass; the limit sent to the model adds room for a model that thinks before it writes | 2,048 | 512–32,000 |
| **Attendance reply size tokens** | The reply size of the attendance check at the end of a meeting | 2,048 | 512–32,000 |
| **Summary reply size tokens** | The reply size of the end-of-meeting summary | 4,096 | 512–32,000 |
| **Repeated insight similarity percent** | The share of words two insights must share to count as the same insight; 100 compares the whole text | 75 | 50–100 |
| **Call audio silence seconds** | How many seconds the call audio must be silent, while the microphone has speech, before the assistant says it hears no call audio | 30 | 10–600 |


### Generate Summary

After you click **Stop**, Codayak analyses the speech since the last insight pass and, when the meeting recorded audio for speaker re-separation, runs that step. It writes no summary until you ask for one, so you can correct the transcript and name the speakers first. **📄 Generate Summary** produces a meeting-wide brief — key decisions, action items grouped per person, unresolved questions, and a structure shaped by the meeting type. Copy it, print it or save it to Markdown. The summary also records **attendance** — who was present and who was absent — worked out from the roster and the transcript.

The summary is **read-only over your transcript**: it is generated from the transcript exactly as attributed (the provider's diarisation plus your renames and reassignments), with the original live transcript supplied as weaker reference material, the meeting client's attendee list, and your Domain terms as authoritative vocabulary. It never rewrites or re-attributes a transcript line — a voice you left as *Speaker N* appears as *Speaker N* in the summary — which is why naming speakers before generating gives the most readable result.

If any voices are still unnamed (labels like *Speaker 2*), Codayak asks before proceeding: a dialog lists the unnamed speakers and reminds you they will appear as *Speaker N* in the summary. The dialog is titled *Unnamed Speakers*; **Cancel** takes you back to name them with the Rename speaker buttons, and **Continue** generates anyway — the right choice when you genuinely can't identify a voice. Neither button is the default, so Enter never starts the summary.

Both outputs name the **meeting type** so a reader can tell at a glance which meeting it was: the print heading reads e.g. `Team Standup Meeting summary — 27 July 2026`, and the default save filename is `team-standup-meeting-summary-20260727-134500.md`. The type used is the one the summary was *generated* with, so changing the drop-down afterwards doesn't relabel an existing summary.

**Attendance and attribution warnings.** Before the summary is written, Codayak runs a read-only *attendance analysis* on a [worker](#workers) — who actually attended, who was absent — which becomes a hard constraint on the summary (an absent person is never listed as a participant or credited with statements). Codayak also cross-checks the transcript's hand-off cues ("over to you, X") against the attribution: any mismatch is listed in the summary as an **attribution warning** for you to re-check — never silently relabelled.

> **Tip:** renaming a speaker relabels every past line for that voice retroactively — including in the buffer the summary is built from — so a name you assign at any point is applied consistently throughout. What you see in the transcript pane when you click Generate Summary is exactly what gets summarised.

---

## DevOps integration

Connect Codayak to your **Azure DevOps** and/or **GitHub** so it can search and update work items/issues, read and comment on pull requests, and read/write wiki pages — all from chat. Configure it under **Settings → DevOps**; each platform works independently, so you only need to set up the platform or platforms you actually use.

The **Settings → DevOps** tab has three rows: platform credentials (Azure DevOps left, GitHub right), then two team-wide rule sets applying to both platforms — **Coding Style Rules** and **Pull Request Review Rules**. Both are free-text Markdown, both feed the LLM through tool descriptions, and both share a four-button toolbar: **Generate from Repository… / Export… / Import… / Reset to Defaults**.

### Credentials

Each platform supports **multiple connections** with one marked active. The **Connection** drop-down at the top of each side lists every connection you've configured; the fields beneath it edit whichever one is selected, and **Add** and **Remove** change the list of connections. The selected connection is the **active** one — it's what every tool call, PR review, and wiki operation for that platform uses. Give each connection a **Name** (it's what appears in the dropdown and in the *Add Ref Wiki* picker).

Switching the drop-down saves your in-progress edits into the connection you're leaving, so nothing is lost. Connections, removals and the active selection are saved at once.

**Azure DevOps** — per connection: Name, Organisation, Project, PAT, and default repository. **Where to get the PAT:** in Azure DevOps, click your avatar (top right) → **Personal access tokens** → **New Token**, set **Organization** to the organisation this connection uses (a token for **All accessible organizations** stops working on 27 January 2027), grant at minimum **Work Items (Read, write, & manage)** and **Code (Read)** scopes (add **Wiki (Read & write)** if you'll use the wiki tools), then paste the generated token here — it's shown only once, so copy it before closing the dialog. Tools: `ADO_SearchWorkItems`, `ADO_GetWorkItem`, `ADO_GetWorkItemAttachment`, `ADO_GetWorkItemHistory`, `ADO_CreateWorkItem`, `ADO_UpdateWorkItem`, `ADO_AddWorkItemComment`, `ADO_UpdateWorkItemComment`, `ADO_DeleteWorkItemComment`, `ADO_DeleteWorkItem`, `ADO_ListPullRequests`, `ADO_GetPullRequest`, `ADO_GetFileAtCommit`, `ADO_ReviewPullRequest`, `ADO_SetPullRequestVote`, plus wiki tools.

**Attachments on work items.** The three Azure DevOps write tools (`ADO_AddWorkItemComment`, `ADO_UpdateWorkItem`, `ADO_CreateWorkItem`) accept file attachments — say *"take a screenshot and attach it to work item 14384"*, or name any file you attached to the chat or any file in the repo. Codayak uploads each file to the work item's attachment store; **images** (png/jpg/gif/bmp/webp) appear **inline** in the comment or description exactly like a pasted screenshot, and **other files** (logs, documents, SQL) appear under the work item's **Attachments** tab. An update with no new description puts every file — images too — on the Attachments tab so nothing is lost. An unknown or ambiguous file name, or a failed upload, refuses the whole call and nothing is posted. GitHub issues cannot take attachments through the API, so the `GH_*` issue tools say so and ask for a URL instead.

**Reading attachments.** `ADO_GetWorkItem` lists every file on the work item under RELATIONS as `AttachedFile: crash.log (12 KB) — fetch with ADO_GetWorkItemAttachment`; `ADO_GetWorkItemAttachment` (by file name, or by URL when two files share a name) downloads it into the session output folder's `WorkItemAttachments/` and reads it for you: images are shown to a vision-capable model, text-like files (`.txt .log .md .sql .cs .json .xml .yaml .csv …`) are quoted inline with a note when truncated, `.docx/.pdf/.xlsx` text is extracted, and anything else is saved and reported as binary. Files over 25 MB are refused, and a downloaded file is never executed or opened. `GH_GetIssueAttachment` does the same for a file URL in a GitHub issue's text — GitHub issues have no attachment list, and only GitHub's own attachment hosts are fetched with your token.

**History.** `ADO_GetWorkItemHistory` shows a work item's revisions in order — who changed what and when (UTC), one line per field (`State: Active → Resolved`), comments as `Comment added (n chars)`, links and attachments added or removed — skipping bookkeeping-only saves; `GH_GetIssueHistory` shows an issue's timeline (labels, assignments, renames, closes/reopens, milestones, cross-references, comments, commits). Both show the newest 100 entries by default and say how many earlier ones were left out.

**Links.** `ADO_CreateWorkItem` and `ADO_UpdateWorkItem` accept a `links` list — *"make 14384 a child of 14000"*, *"link the spec URL"* — with the types Parent, Child, Related, Predecessor, Successor, Duplicate, DuplicateOf, Tests, TestedBy and Hyperlink. Every target work item is checked to exist before anything is written, and Azure DevOps' own refusal (for example a second Parent) is shown verbatim. GitHub has no link API: the assistant cross-references by writing `#123` or a URL in the issue text.

**Editing and deleting comments.** Every comment in the DISCUSSION section carries its `id=` so the assistant can target it: `ADO_UpdateWorkItemComment` / `GH_UpdateIssueComment` replace a comment's text, and `ADO_DeleteWorkItemComment` / `GH_DeleteIssueComment` remove one. Deletion has the same safety gate as deleting a work item — without your explicit request, only a comment Codayak itself posted in this session can be deleted; anyone else's comment is deleted only when you ask for that specific deletion. The assistant reports whether you asked; no confirmation window is shown.

**Work-item badge.** Codayak shows the work-item number of the item you're working on in the blue repo toolbar and the window title (e.g. `Codayak WI13914 - Coda - <title>`), so multiple Codayak windows on different work items are easy to tell apart. The badge is set when you ask Codayak to work on, fix or implement an item, or when the session has edited files while reading one item. Reviewing never sets it, and a review applies only to the message in which you ask for it. A follow-up such as "ok, go fix it" sets the badge for the one item you were just discussing. The badge clears on Reset Session, and the **×** beside it clears the active work item without resetting anything else. During a Team Mode session the title also shows this instance's role and name, for example `Codayak WI14384 - Leader (Jarod) - Coda - Fix the closing report`; see [Personas](#personas).

**GitHub** — per connection: Name, Repository (`owner/repo`), and PAT. **Where to get the PAT:** on GitHub, go to **Settings → Developer settings → Personal access tokens** (classic tokens are simplest), **Generate new token**, grant the **repo** scope (needed for issues, PRs, and wiki read/write on a private repo — reading a public repo works without it), then paste the token here. Tools: `GH_SearchIssues`, `GH_GetIssue`, `GH_GetIssueAttachment`, `GH_GetIssueHistory`, `GH_CreateIssue`, `GH_UpdateIssue`, `GH_AddIssueComment`, `GH_UpdateIssueComment`, `GH_DeleteIssueComment`, `GH_ListPullRequests`, `GH_GetPullRequest`, `GH_GetFileAtRef`, `GH_ReviewPullRequest`, `GH_SetPullRequestVote`, plus wiki tools.

A platform with no configured connection is silently disabled without affecting the other.

> **Using several connections?** Every `ADO_*` and `GH_*` tool takes an optional `connection` argument naming one of the connections configured above, and every result is headed `Connection: …` so you can see which one answered. A **partial name resolves too**: a fragment matching exactly one connection — a substring, or the org/project (owner/repo) half of an `org/project`-shaped name, e.g. `Lloyds Admin` — is accepted, while an ambiguous fragment is refused with the matching names listed. Wiki tool calls default to the connection their reference wiki was loaded from (see [Reference wikis](#reference-wikis)). Each Codayak window keeps its own active connection — selecting a different organisation in one window no longer switches the others — and in Team Mode each peer advertises which connection it is using.

### Azure DevOps wiki behaviour

The Azure DevOps wiki tools (`ADO_SearchWiki`, `ADO_GetWikiPage`, `ADO_CreateWikiPage`, `ADO_UpdateWikiPage`) resolve and address the wiki belonging to the configured **Project** — you don't name the wiki:

- **Automatic wiki resolution.** Codayak lists the project's wikis and uses the project wiki (the one whose name is typically `{Project}.wiki`, e.g. project `Contoso Admin` → wiki `Contoso-Admin.wiki`). The resolved identifier is cached and re-resolves automatically if you change the Project setting. If the project has no wiki yet, you get a clear "create a wiki first" message rather than an opaque error.
- **Full-text content search.** `ADO_SearchWiki` searches page **body text** (via the Azure DevOps Search service) and returns matching pages with content snippets, so a term that appears only inside a page — not in its title — is still found. This needs the **Code/Wiki Search** extension installed on the organisation and a PAT with wiki read scope; when that extension isn't present, Codayak degrades gracefully to a page-name search and tells you it did so.
- **Create-or-update is unambiguous.** Both `ADO_CreateWikiPage` and `ADO_UpdateWikiPage` create the page if it's missing and update it (with the required version check) if it already exists — so whichever the model picks does the right thing, and an existing page is never accidentally clobbered.
- **Pages are addressed by path**, e.g. `/Our-People` (not the numeric page ID shown in the browser URL).

### GitHub wiki behaviour

GitHub has **no REST API for wikis** — a GitHub wiki is a plain git repository at `https://github.com/{owner}/{repo}.wiki.git`. The GitHub wiki tools (`GH_SearchWiki`, `GH_GetWikiPage`, `GH_CreateWikiPage`, `GH_UpdateWikiPage`) and the GitHub flavour of *Add Ref Wiki* therefore work by **cloning the wiki's git repository** and reading/committing its Markdown files directly:

- **Local cache.** The wiki is cloned once into `%LOCALAPPDATA%\Coda\wiki-git-cache\{owner}_{repo}` and refreshed with a pull on each use — never inside your working repository. The cache is disposable: a corrupt copy is deleted and re-cloned automatically.
- **The first page must already exist.** GitHub only creates the wiki repository when the first page is saved in the repo's **Wiki tab** — until then there is nothing to clone, and the tools report exactly that: *"No wiki exists for {owner}/{repo}. GitHub wikis are created by saving a first page in the repo's Wiki tab."*
- **PAT scope.** Reading a **private** repo's wiki and any wiki **write** needs a classic PAT with `repo` scope; public wikis can be read without special scope. The PAT is passed only through git's credential handshake — it never appears in URLs, logs, or error messages.
- **Page names are tolerant.** Pages are Markdown files at the wiki root, named per GitHub's convention (spaces become hyphens: `Deployment Guide` → `Deployment-Guide.md`). Reads resolve the name verbatim first, then with spaces→hyphens, then case-insensitively, and report which file resolved.
- **Create vs update.** `GH_CreateWikiPage` is create-or-update (an existing page is updated, matching the ADO tools); `GH_UpdateWikiPage` requires the page to exist and says so plainly when it doesn't. Writes are committed as `Coda <coda@local>` and pushed; a concurrent edit is reconciled with one automatic pull-and-retry.

### Coding Style Rules

Free-text Markdown describing your team's standards — naming, async patterns, error handling, brace style, doc expectations. Injected into the description of every write-bearing tool so the LLM matches house style *as it composes the call*, not as an afterthought. Blank: the assistant uses its own judgement.

### Pull Request Review Rules

A single Markdown box applying to **both** ADO and GitHub PR reviews (platform-specific subsections live as their own headings inside the same blob). Injected into both review tools. **Reset to Defaults** replaces the box with the built-in starter set after you confirm with **Reset**, and saves it at once.

Note on GitHub votes: a `GH_SetPullRequestVote` REQUEST_CHANGES vote submits a brief default comment ("Changes requested — see review comments.") because GitHub requires one on a changes-requested review, and a changes-requested review only hard-blocks merging on repositories with a branch-protection rule requiring reviews — an unprotected repo shows the state but still permits merge.

### The four buttons

- **Generate from Repository…** — hands the source-code map plus a sample of files to a **worker** and extracts the de-facto rules from what the codebase actually does. Asks **Replace / Append / Cancel** if the box already has content.
- **Export… / Import…** — round-trip the rules to a `.md` file (source-control your standards alongside the repo). Import asks first when the box has text: *Replace the current rules with the contents of the loaded file? Your current text will be lost.*, with **Replace** and **Cancel**.
- **Reset to Defaults** — asks first (*Reset Coding Style Rules* or *Reset Pull Request Review Rules*, with **Reset** and **Cancel**, and no default button), then loads the built-in text into the box and saves it at once: for the Coding Style Rules the built-in defaults, which include the logging requirement, and for the Pull Request Review Rules the built-in starter set. Your own rules in that box are lost; the other box is not touched.

Changes are saved at once.

---

## Skills

Skills are reusable instruction documents the assistant loads **automatically when the task matches** — modelled on GitHub Copilot's Skills. Typical examples:

- *"Working on the Contoso application"* — the conventions, gotchas, and domain knowledge for one specific codebase.
- *"Creating work items for project X"* — exactly what information a work item must include, which fields to set, the team's phrasing conventions.

Manage them in **Settings → Skills**. The top of the page holds **Enable skills** (the master switch, **on** by default) and, beside it, **Allow Codayak to propose skills** (off by default — see [Skills Codayak proposes](#skills-codayak-proposes)). Below them an **Advanced** section, closed each time you open Codayak, holds the eleven matching settings listed under [Active skills](#active-skills), in aligned rows at the right of the page. Below sit an entry form on the left and the skill list on the right (Enabled | Always | Name | Source | Description columns; Description takes the remaining width). The form's first row is **Name** with the **Add**/**Save** and **Cancel** buttons at its right edge; the per-skill **Enabled** and **Always apply** checkboxes sit on the row beneath it, followed by **When the assistant should load this skill** and **Skill body in Markdown**.

**Untick Enable skills to switch the whole feature off without deleting anything.** With it off, no skill is advertised or loadable (the LoadSkill tool is not registered and refuses if called), always-applied skills are not injected, and Codayak cannot propose skills whatever the proposals switch says. Every other control on the tab greys out — the list and your skills are kept exactly as they were and come back the moment you tick it again. The switch persists immediately and takes effect on the next send.

- **Add a skill** — type the Name/Description/Body straight into the form and click **Add**; the skill appears in the list and the form clears for the next one.
- **Edit a skill** — select it in the list; its details fill the form, the button changes to **Save**, and a **Cancel** button appears. Save writes the changes back; Cancel abandons them.
- **Delete** (below the list) removes the selected skill after confirmation: *Delete the skill 'X'? This cannot be undone.*, with **Delete** and **Cancel**.
- **Restore Built-in Skills** (beside Delete) restores the built-in skills to their shipped text — see [Built-in skills](#built-in-skills).
- The **Enabled** checkbox applies to **that skill only** — untick it to park a skill without deleting it (the list's Enabled column shows a ticked or unticked box).
- **Always apply** injects the skill's full body into **every** conversation under an `ALWAYS-APPLIED SKILL: <name>` heading instead of loading it on demand, and drops it from the LoadSkill catalogue. Use it for the few skills that must hold in every conversation — a house style, a safety rule — and remember it costs the skill's full length in context on every turn. The list's **Always** column shows which skills are set this way; a disabled skill is never injected, whatever the flag.

Add, Save, and Delete persist **immediately** (like the Memory tab) — no separate Save click is needed.

### Built-in skills

Codayak ships with 43 skills, ready to use the first time you open the application. Each is **enabled** and loads **on demand**: the assistant sees its name and description and loads the full text only when the conversation needs it, so the standing prompt does not grow. The **Source** column reads **Built-in** for these skills and **User** for the ones you add.

| | | | |
|---|---|---|---|
| Backend development | Database development | UI and UX design | Testing and QA |
| Business analysis | DevOps and releases | Security review | Data and reporting |
| Technical writing | Project delivery | Finance and accounting | Health information |
| Legal information | Customer support | HR and people | Marketing and content |
| Education | Procurement | Real estate | Cyber investigation |
| Office admin | Operations | Business growth | Game development |
| Art and illustration | 3D modelling | Film and video | Engineering design |
| Product innovation | Research methods | Maths and statistics | Physics |
| Machine learning | Creative writing | Chemistry | Biology |
| Economics | Music and audio | Architecture | Translation |
| Mobile apps | Languages and culture | Pull request review | |

Earlier builds used longer names for thirty-one of these skills, for example QA and test engineering for Testing and QA, and Marketing and copywriting for Marketing and content. An update renames your copy in place and keeps its text, its Enabled and Always apply settings and your choice to delete it; a copy you have not edited also takes any re-worded description, and a copy whose name you changed keeps your name. An update adds the skills you do not have yet and leaves every skill you edited or deleted as it is; if one of your own skills already has a new skill's name, the new one is added as the name followed by (built-in).

- **Edit them freely.** Select a built-in skill, change anything, and click **Save**. An edited built-in skill is never overwritten by an update; Source stays Built-in. Tick **Always apply** to inject one into every conversation.
- **Your own skills are never touched.** An update to Codayak never changes or removes a skill you added.
- **A built-in skill you delete stays deleted** when Codayak updates; **Restore Built-in Skills** brings it back.
- **Restore Built-in Skills** restores every built-in skill to its shipped text, enabled and on demand, and re-adds any you deleted. A dialog asks whether to **Keep My Skills** or **Delete My Skills**; the status line then states how many skills were restored and how many of yours were kept or deleted. Cancel changes nothing.
- **The team's rules come first.** When the Coding Style Rules and PR Review Rules are in use, the assistant is told that they take precedence over anything in a skill.

### How activation works ("auto by intent")

Only each skill's **name and description** are advertised to the model, as part of a `LoadSkill` tool — roughly one line of context per skill, regardless of how large the bodies are (progressive disclosure: the full text loads only when a skill is used). When the model judges that the current task matches a skill's description, it calls `LoadSkill` and receives the full body, then applies it. This means:

Codayak also chooses skills itself: it matches each request against the skill descriptions and keeps the chosen skills active for the conversation — see [Active skills](#active-skills). The assistant can still load a skill itself with `LoadSkill`; that skill becomes active too. Skills you tick **Always apply** reach delegated tasks too, and a delegated task gets the skills chosen for its own title and instructions.

The settings that control the choosing are listed under [Active skills](#active-skills).

- **The description is the trigger.** Write it as a clear "load this when…" sentence: *"Load when creating or updating Azure DevOps work items for the Contoso project."* A vague description means the skill won't fire when it should.
- **A big skill library costs almost nothing** until a skill is actually used.
- **Untick Enabled** to park a skill without deleting it — it disappears from the model's view entirely. With no enabled skills, the LoadSkill tool isn't registered at all.

Skills are deliberately separate from the DevOps tab's **Coding Style Rules** and **PR Review Rules** — those are injected at specific, targeted points (write-bearing tools and the PR-review tools) and are always active; skills are general-purpose and loaded on demand.

### Active skills

A skill is a system prompt for a topic, so Codayak keeps it for the conversation instead of applying it to a single message.

**How a skill becomes active.** There are four ways, and the toolbar tooltip names which one applied: Codayak chose it for your request (`matched`), the assistant loaded it with `LoadSkill` (`requested`), you named it in your message, for example *"use the Backend development skill"* (`named`), or your system prompt called for it at the start of the conversation (`system prompt`). Codayak chooses in two steps. First it scores each skill's name and description against your request (with the on-device embedder, or by word overlap when the embedder is not available) and shortlists the closest. Then, only when its answer could change which skills are active, your worker model makes one short call to decide which of them the request needs; this step is skipped when that model is a self-hosted server or its recent decisions timed out, and then a skill is active only when you name it or the assistant loads it. That happens when there is room for another skill, or when a shortlisted skill matches clearly better than the weakest active one (see below). Codayak never asks the worker model just to confirm that nothing should change, so a conversation that stays on one topic makes no extra model call after the first message. If the call fails or runs out of time no skill is added and the message goes ahead. A skill you name or the assistant loads applies at once. A delegated task's skills are chosen the same way from its title, the start of its brief and its role, so the role you give a peer counts. If Codayak could not read the answer at your first message, it reads your system prompt again on the next message, so a persona's skill is not lost.

**How long a skill stays.** An active skill is held for the conversation. Changing the active skills rewrites the prompt cache the provider keeps, so a skill leaves only when one of these happens:

- **You move on.** Tell the assistant to stop using it or change to different work, and it releases the skill.
- **A clearly better match takes its place.** When the number of active skills is full, each request is scored against every active skill too. The margin is the new skill's score minus the weakest active skill's score on that request. At **Replace now margin** or more, the new skill replaces the weakest one on that request. From **Replace margin** up to that, it must beat the weakest by at least **Replace margin** on **Replace after requests** requests in a row. Below **Replace margin**, nothing changes and the worker model is not asked.
- **A skill the worker model turned down is not offered again at the same match.** When there is room for another skill and the worker model declines a skill, the next request does not ask about that skill again unless it now matches by at least **Replace margin** more than before, or a different skill joins the closest matches.
- **It stops matching.** An active skill whose score on a request is below the match threshold by **Release margin** or more counts a miss. **Release after misses** misses in a row release it; a request where it scores above that line starts the count again.
- **It goes unused (optional).** **Drop unused after** is 0 by default, which means a skill is never dropped for going unused. Set a number of requests to drop a skill that has not appeared among the closest matches for that many requests in a row.

A skill you named, the assistant loaded or your system prompt called for stays until you release it or reset the conversation: it is never replaced or released by score and never dropped for going unused. Replacing, releasing for misses and dropping all wait until a skill has been held for at least **Minimum hold** requests and for as long as the conversation's prompt cache stays valid (five minutes or one hour, whichever the last message was saved for), whichever is longer. Only your own instruction to stop overrides the hold. **Reset Session**, in every mode, and a new conversation clear every active skill. **Restore Session** activates none; the recap names the skills that were active when the conversation was saved, under their current names.

**Where you see them.** The active skills show on the blue Working Folder bar, between the repository path and the work item badge: a small lightbulb and the skill names, shortened with an ellipsis when the list is long. Hover for the full list: every active skill name first, then each skill with how it became active and its score, for example *Testing and QA — matched 0.53*. The toolbar entry is hidden while no skill is active, and a Team Mode peer's window shows the skills of the task it is running the same way. Skill changes are not written into the chat; the log records each one.

**Settings → Skills → Advanced:**

| Setting | JSON key | Default | Range | What it does |
|---|---|---|---|---|
| Active skills | `activeSkillsMax` | 3 | 0 to 5 | The most skills active at once. 0 turns automatic choosing off. It replaces the earlier *Skills per turn* setting, and an old value is carried over once. |
| Shortlist size | `skillShortlistSize` | 5 | 1 to 10 | How many of the closest skills are put forward when Codayak decides. |
| Match threshold | `skillMatchThreshold` | 0.40 | 0.10 to 0.95 | How closely a skill's description must match a request to be put forward. |
| Minimum hold requests | `skillMinimumHoldTurns` | 5 | 1 to 50 | The fewest requests a skill stays active before a better match can replace it or it can be released for not matching. |
| Drop unused after requests | `skillDriftTurns` | 0 | 0 to 50 | How many requests in a row a skill can go without appearing among the closest matches before it is dropped. 0 keeps every skill for the whole conversation. |
| Replace margin | `skillReplaceMargin` | 0.10 | 0.02 to 0.40 | How much better than the weakest active skill a new skill must match a request before it can replace it. |
| Replace now margin | `skillReplaceNowMargin` | 0.20 | 0.05 to 0.50 | The margin at which a new skill replaces the weakest active skill on the first request. Never lower than the replace margin. |
| Replace after requests | `skillReplaceConsecutiveRequests` | 2 | 1 to 5 | How many requests in a row a margin between the two figures must hold before the new skill replaces the weakest one. |
| Release margin | `skillReleaseMargin` | 0.10 | 0.02 to 0.40 | How far below the match threshold an active skill's score must be for a request to count against it. |
| Release after misses | `skillReleaseAfterMisses` | 3 | 1 to 10 | How many requests in a row can count against an active skill before it is released. |
| Task brief scored length characters | `skillTaskBriefHeadChars` | 1200 | 200 to 8000 | How much of a delegated task's brief, from its start, is scored when choosing its skills. The title is always scored in full. |

**Always apply is unchanged.** A skill you tick **Always apply** is part of every conversation's prompt, is never released, and does not count towards the active skills limit.

**Prompt cache.** Active skills sit together in one block after the standing instructions and the tool list, and before the response style. Adding or releasing a skill does not change anything ahead of that block, so the prompt cache before it stays valid. While the prompt cache is still warm, the block itself is not rewritten either: a skill that becomes active is described in a short note with your next message (*Active skill — applies for the rest of this conversation*), and one that is released is named in a note (*No longer active*). The block is written again with the full set once the prompt cache has lapsed, or after Reset Session or Restore Session. The blocks that change most often sit last: the standing instructions, the tool list and the maps come first, then the active skills, then the response style.

### Skills Codayak proposes

The assistant can also *propose* a skill of its own — but only when **Allow Codayak to propose skills** is ticked on **Settings → Skills**. It is **off by default**: with it off the SearchSkills / CreateSkill / UpdateSkill tools are not registered at all and Codayak cannot create or edit skills itself (you can still write them on the tab); the tick persists immediately and takes effect on the next send. With it on, after the assistant has just completed a multi-step procedure that is clearly reusable — a project-specific workflow, a recurring fix recipe, a checklist you had to teach it — and **SearchSkills** shows nothing already covers it, it may call **CreateSkill** (at most one proposal per session unless you ask for more). The chat shows `Skill proposed: <name> (disabled — enable it in Settings → Skills)`.

- **Disabled until you enable it.** A proposed skill is saved with Enabled unticked and is never advertised to the model until you review it and tick **Enabled** on the Skills tab. The assistant cannot enable a skill itself.
- **The marker.** The list's **Source** column reads *Codayak* for these skills (it reads *Built-in* for the skills that ship with Codayak and *User* for skills you wrote). Enabling or editing a proposed skill keeps the marker — it records where the skill came from, nothing more.
- **Editing and deleting.** Select the skill in the list to edit its Name, Description or Body exactly like your own, then **Save**; **Delete** removes it. The assistant may edit a skill it proposed through **UpdateSkill** (description and body only), but a skill you authored is read-only to it — the tool tells it to ask you to make the change in Settings → Skills.
- **Duplicates.** CreateSkill is refused when a skill with the same name already exists, or when the description overlaps an existing skill's description by 80 % or more, unless the assistant passes `force=true` for a genuinely different skill. Descriptions are capped at 300 characters and bodies at 20,000.

---

## Database execution

The **ExecuteSql** tool lets Codayak run real SQL against a relational database so it can query data, inspect schema, and — crucially — *test the database code it writes* rather than handing you SQL it has never run. The tool runs the SQL text it is given; its safeguards are the consent gate below, a read-only guard for registered test databases marked read-only, and the **Write to Repo** switch. On by default; turn it off at **Settings → Tools → Database Execution**. Databases you register under **Settings → Testing** are addressed by name (`testDatabase`) and used without asking; a `{{secret:name}}` placeholder in a connection string is resolved for the connection only. See [Settings → Testing](#settings--testing-accounts-databases-and-contact-details).

### Engines

Five engines are supported via bundled ADO.NET drivers, so nothing needs installing:

| Engine | `engine` value | Driver |
|---|---|---|
| SQL Server / Azure SQL | `sqlserver` | Microsoft.Data.SqlClient |
| PostgreSQL | `postgresql` | Npgsql |
| MySQL / MariaDB | `mysql` | MySqlConnector |
| SQLite | `sqlite` | Microsoft.Data.Sqlite |
| Oracle | `oracle` | Oracle.ManagedDataAccess.Core |

A request for any other engine returns a clear "no bundled provider" error, which flows back to the model so it can explain the situation to you.

If a bundled driver itself fails to load, the error names the engine, the driver assembly, and the exact file or type that could not be loaded, followed by: *"This usually means the installed application folder contains stale files from a previous version — reinstall Codayak, or delete files in the install folder that are not part of the current release."* Your settings and memories under `%LOCALAPPDATA%\Coda` are never touched by a reinstall.

### No configuration — the model drives the connection

There is nothing to set up. The model supplies the **engine** and a **connection string** — either found in the code it's working on (e.g. a `web.config`/`appsettings.json`) or built from connection details you give it in chat. After a command succeeds, that database is remembered for the rest of the session, so later calls can simply reuse it rather than retyping the connection string (when several databases have been used, the model names the one it means). There are no *persisted* connections and no stored credentials — the memory lasts only until you reset or restore the session or close Codayak. A database is remembered as soon as its connection opens — even if the first command then fails (a mistyped table or column name, say) — so the model's retry reuses it instead of asking for the connection string again.

### The safety gate: permission by kind of command

Codayak asks before it runs a command on a database. You allow one **kind of command** on one **database** at a time, and your answer holds for the rest of the session. Concretely:

- **A dialog titled *Database Access Request* appears first**, showing the **engine**, the **target** (host/database), the **kind of command** (a read, a data change or a schema change), the **credential-masked connection string**, and the **exact SQL**. It runs only if you click **Allow**; **Refuse** is the default, and Escape also refuses. When the assistant reports that you asked for the command, the dialog says so; it still asks.
- **Once you allow a kind of command on a database**, Codayak runs that kind there without asking again. Allowing reads does not allow data changes, and allowing one database does not allow another.
- **A test database with Without asking ticked** → runs without a prompt, and its **Read-only** setting still applies.
- **A scratch database** → an in-memory SQLite database (`Data Source=:memory:`) runs without a prompt, because it holds none of your data and is gone when the call ends. Codayak uses one to try out SQL. The Write to Repo rule still applies to it.
- **Denied or unattended** (e.g. a headless/Team-Mode context with no one to prompt) → the command is refused and the refusal is returned to the model. Denials aren't remembered: reconnecting later simply prompts again.

Approvals are cleared when you reset the session or restore one (see [Restore Session](#restore-session)), so a restored session asks again. The exceptions are a registered test database with **Without asking** ticked and a scratch database.

### Results and errors

- **Queries** (SELECT and friends) return a row-capped JSON result set (columns + rows; default cap 200 rows, flagged when truncated).
- **INSERT / UPDATE / DELETE / DDL** return the rows-affected count.
- **Any database error** — bad credentials, unreachable host, syntax error, a missing/unsupported driver — is returned **verbatim** so the model can diagnose it and tell you how to fix it. The error number and message are also written to the log as a warning (`Database command failed on sqlserver — number=…, message=…`). When SQL Server reports an unknown column or table (error 207 or 208), the result ends with a hint to read the table's columns from `INFORMATION_SCHEMA` first rather than guess names.
- **Transient failures are retried once.** A SQL Server timeout, a dropped connection or a transient Azure SQL error (throttling, for example) is retried automatically after about three-quarters of a second; on the other engines a failure is retried when its message reports a connection or login timeout. A write is retried only when the connection never opened, so a statement is never executed twice.
- Optional per-call controls: **maxRows** (default 200) and **commandTimeoutSeconds** (default 30). You can change both defaults under **Settings → Tools → Advanced**: **Database row limit** (1 to 10,000) and **Database command time limit seconds** (5 to 600); a request may still ask for its own value.

---

## Research panel

The **Research panel** (the `DeliberateResearch` tool) is Codayak's "generate several alternatives before converging" capability. Instead of answering a hard question with a single line of reasoning — the failure mode where a model latches onto one plausible-but-wrong path — it fans out a small cohort of independent worker models in parallel over the *same* question (multi-perspective fan-out) and hands every perspective back to the main model to judge.

### How it works

1. **Fan-out** — it spawns *N* workers (configurable 0–10, default 6). Each takes the next **analytical angle** in this order, so the default six use the first six — simplest solution, failure modes, first principles, an adjacent-field expert, the steelmanned opposite, the pragmatist on a deadline, long-term maintainability, evidence-vs-unknowns, the user's lens, and a hybrid-seeking synthesiser — and a **temperature spread** from conservative (0.2) to exploratory (1.0). Varying the *framing*, not just the temperature, is what actually widens the search of the problem space.
2. **Collate** — every worker's labelled perspective is gathered into one deliberation brief (failed/timed-out workers are reported, not silently dropped).
3. **Judge** — the **main chat model** reads the brief, compares where the angles agree and conflict, discards weak arguments, and recommends the best next step (or the best combination), citing which angles it drew on. The panel deliberately does **not** pick a winner itself, because only the main model has the full conversation context.

It **writes no files** — the output is a deliberation brief, not an artefact. The worker cohort runs on your [workers](#workers).

### When it runs

Three independent settings — two request tick boxes and one choice — control when the panel runs:

- **Research requests** (default **on**) — you ask for it directly: "research this from several angles", "give me the alternatives before we decide".
- **Design and requirements requests** (default **on**) — you ask Codayak to design an app, or draft a spec/requirements document; the panel fans out over the design question before Codayak commits to one structure.
- **Use without being asked** (default **User Prompted**) — governs ONLY Codayak firing the panel unprompted, with no request for research or design. Four levels, the same words as the Trust Engine's **Self-verify**:
  1. **User Prompted** *(default)* — never starts on its own; the two tick boxes above are the only way the panel runs.
  2. **Conservative** — starts the panel when genuinely struggling to find a solution.
  3. **Standard** — as Conservative, plus before consequential or hard-to-reverse decisions.
  4. **Pedantic** — as Standard, plus whenever a decision has more than one plausible approach.

Even at Pedantic, unprompted use is reserved for genuine impasses and high-stakes forks, not every hard question.

### Configuring it

**Settings → Tools**, in the *Research Panel* box below the tool-call limits:
- **Worker perspectives** — the default cohort size, from 0 to 10. **0 disables the tool entirely** (it disappears from the model's toolset). The model may request a different count per call, kept within the same range.
- **Research requests** / **Design and requirements requests** — the two request tick boxes described above.
- **Use without being asked** — the four-level choice described above; controls only unprompted use.
- The **Research Panel** toggle among the per-tool toggles in the same tab is the master on/off switch for everything configured above.



---

## Workers

Workers run background tasks: every model call Codayak makes that is not your main chat is handed to a worker. **Settings → Worker Models** lists the *worker models*, the lower-cost models you have nominated as usable for workers. A worker is created when it is needed from one of those worker models, which the worker pool picks by policy (model routing) and, when one fails, passes the task to the next capable worker model (failover). Five large reads can create five workers; a worker model is not a worker and does not limit how many there are. You manage worker models in **Settings → Worker Models**, where each row also shows the calls, tokens in and out, failures and average time of that worker model in this session. The toolbar always reads **Worker Models**, the name of the tab it opens: hover over it to see how many worker models you have, the policy and each worker model's status, and click it to open **Settings → Worker Models**. The **Operations** page lists the workers in the pool now with what each has done (tasks run, calls, tokens, failures, average time and cache hit rate) and whether it is busy.

### What uses them

- **[Coordinator](#the-coordinator-multi-file-builds)** — every worker session in a multi-file build.
- **[Research panel](#research-panel)** — every worker in the fan-out cohort.
- **[Memory evolution](#learning-memory)** — the merge/supersede/link pass after a new memory is inserted, and the short decisions that choose lessons and skills.
- **[Manual memory creation](#learning-memory)** — the **Create Memory** window.
- **[Rule generation](#devops-integration)** — the DevOps **Generate from Repository…** buttons.
- **[Session restore](#restore-session)** — distilling saved conversations into a compact session summary.
- **[Meeting Assistant](#meeting-assistant)** — the analysis, attendance check and summary.
- **Verification** — the Trust Engine's checks.

One list drives them all.

### Default behaviour

With no worker models, your main model does all background tasks. Nothing needs configuring.

### Adding a worker model

Click **Add**, then choose the provider (any hosted provider or a self-hosted server) and the model. You can change the name, which starts as the model id made unique, and untick **Enabled** to keep the worker model idle. You are never asked what the model can do: its context window, output limit, price, capabilities, the kinds of task it suits and its quality rank are filled in from what Codayak already knows and shown on one line, for example `256k window - tools - images - suited to: short decisions, summaries, research`. A self-hosted model is free.

A model Codayak knows nothing about is checked by itself as soon as you choose it, with a progress bar. Under **Advanced**, **Check This Worker Model** runs the check again. It runs a short test for each kind of task (short decisions, summaries, research, verification, writing) — a pick-one answer, a summary, a read-only tool call, a planted-defect check with a clean sample, and a small function — ticks the kinds it answers correctly, unticks the others with the reason, shows how long each took and records the speed. **Cancel** stops it. If you tick a kind of work by hand after it did not pass, Codayak remembers that you chose it and keeps it ticked the next time you check the worker model. **Advanced**, closed until you open it, holds everything that was filled in so you can change it: the work the worker may take, its quality, output limit, effort, prices, context window, capabilities and temperature. A value you change is kept, and the line says it was adjusted by you. **Edit** and **Remove** work on the selected worker model; **Remove** asks first, with **Remove** and **Cancel**. Adding, editing and removing a worker model, and choosing the worker selection policy, take effect at once; the limits under **Advanced** are saved when the box loses focus. **Effort** and **Temperature** under **Advanced** say **Same as main model** when left unset, and a worker call then uses the effort and temperature of the model chosen on the toolbar. Under the list, **Model Prices** shows the models of the providers that have a key, most expensive first, with their provider, input and output prices per million tokens and the work they suit; a price that is not known shows *not known*. When a provider refuses a worker model's key or reports that its account is out of credit, the task moves at once to the next worker model or the main model, the worker model shows **Account problem** (its tooltip gives the reason) for the rest of the session, and the status line tells you once; editing the worker model or pressing **Check This Worker Model** tries it again.

Double-click a model in **Model Prices**, or select it and press Enter, to add it as a worker model with the details Codayak already knows; a model that is already in the list is selected instead.

The **Worker Models** list is ordered most expensive first and has the columns **Name**, **Provider / Model**, **Input**, **Output**, **Suited to** and **Status**; prices are per million tokens, or *not known*. Each worker model shows its status: **Ready**, **Not checked**, **Cooling down until** a time, **Account problem**, **Not used: above main model** or **Disabled**; hover the **Status** heading, or any status, for what it means. A worker model that costs more than the main model, or ranks higher when the prices are not known, is not used while that model is selected and shows **Not used: above main model**; it stays in the list and is used again when you choose a model that costs the same or more. A self-hosted worker model is never held back.

A worker is only chosen for a task that needs a capability when you have marked that capability **Yes**; a task that needs tools, for example, never goes to a worker whose tool support is unknown. A task that needs a reply in a fixed structure is the exception: it goes to a worker marked **Yes**, or to an unmarked worker on Anthropic, OpenAI, xAI, Google, MiniMax, Moonshot, Zhipu or Microsoft; a self-hosted worker needs **Yes**.

### Policy

The **Worker selection policy** decides which worker is tried first for a task: **Cheapest**, **Fastest**, **Best**, or **Balanced** (the default), which uses the cheapest worker for short decisions and summaries and the best one for research, verification and writing. No policy ever spends main-model tokens on choosing.

### When a worker cannot do the task

If a worker fails or returns something unusable, Codayak tries the next capable worker and finally your main model. This holds for every use above: verification checks, the coordinator, the research panel, rule generation, session summaries, the Meeting Assistant and the spoken-response summary. The skill chooser makes one attempt only, because it runs while you send. A request a model refuses as too long goes on only to a model with a larger context window, and the refusal does not pause the worker. A worker that fails twice in a row is set aside for five minutes so an unreachable server does not slow every send. The figures are under **Advanced**: **Failures before pause** (default 2; 1 to 100), **Pause time seconds** (default 300; 0 to 86,400; 0 turns the pause off) and **Check time limit seconds** (default 90; 5 to 600).

### Parallel tasks

Workers run tasks at the same time. How many is set under **Advanced**: **Tasks at a time** for all workers together (default 4; 1 to 64), **Per hosted worker** (default 2; 1 to 32), **Per self-hosted worker** (default 1; 1 to 32; the default is low because a local server usually answers one request at a time) and **Per provider** (default 4; 1 to 64; low so one key's rate limit is respected). When no worker has a free place, a task waits and its result says it was queued. A task waits for its first-choice worker for **Wait for first choice seconds** (default 20; 0 to 86,400) and then moves to the next capable worker; with the **Fastest** policy it moves on at once. After **Longest wait seconds** (default 600; 1 to 86,400) with no free worker, the main model takes the task. A worker that answers that it is overloaded or rate limited is left alone for **Overload pause seconds** (default 30; 1 to 86,400), a back-off after which it runs one task fewer at a time for the rest of the session. **Cancel** stops every task in flight. A task that changes files never runs beside another task that changes files in the same repository. Verification runs its independent advisory checks together, each within the token budget it was admitted against; the checks that depend on what an earlier check spent stay in order.

### Handing tasks to workers

When at least one worker is enabled, your main model can hand read-only tasks to the pool with one tool, **Coda_Workers_Offload** (task offloading: each task runs in parallel with its own tool-calling loop). It takes a list of tasks and runs them together, so several questions cost the time of the slowest and what the workers read does not fill the main model's context. Each task has a kind (**Short decisions**, **Summaries**, **Research** or **Verification**), instructions written so that someone who has seen nothing of the conversation can do it, optional files to read first, an optional session and an optional worker. Results come back in the order the tasks were given, each naming the worker that ran it, the time, the tokens in and out, the cache read and written, and the session. A task that fails is reported on its own and the others still return. **Writing is not offered through this tool: workers only read.**

What each kind of task can do:

| Kind | What a worker of that kind can do |
|---|---|
| **Short decisions** | Uses no tools and answers from the instructions alone. |
| **Summaries** | Reads source files and documents. |
| **Research** | Reads, searches and lists the repository and documents, looks at images, searches the web, reads Git status, differences, history and branches, builds a working set of files, reads Codayak's own documentation, searches the lessons in Learning Memory (read only, when **Workers use lessons from Learning Memory** is on), and reads work items, their attachments and history, pull requests, files at a commit and wikis from your Azure DevOps and GitHub connections. |
| **Verification** | Does everything Research does, and also builds the repository, runs its tests and reads registered test databases. It receives your team coding-style and review rules, which no other kind does. |

A worker can never write, change, delete, commit, post, comment, review or vote, and it cannot use the browser, the desktop, image or video generation, Team Mode, scheduled tasks, the task list or MCP servers, and it cannot create, change or rate memories or load skills; the only memory tool it can have is the read-only search of lessons. It cannot hand work on to other workers. A worker sees the text of its task and what it is given (see **What a worker is given** below), but not the conversation and not the repository map, so name the work item number, the branch or the files it needs. A worker that builds or runs tests waits while another build or test run is going, and its result says it waited. A worker reads a database only by the name it has under **Settings → Testing**, and only when that database is set to read only and to be used without asking.

Three switches under **Settings → Worker Models → Advanced** turn these abilities off for every kind: **Workers may build and run tests**, **Workers may read registered test databases** and **Workers may read work items, pull requests and wikis**. All three are on by default. A switch takes effect for the next conversation or when the worker list is next refreshed.

### What a worker is given

A worker is given your system prompt, skills and the lessons that match its task, so it works the way you have set Codayak up to work. It is not given the repository map or the main model's guidance for its own tools. Three switches under **Settings → Worker Models → Advanced**, all on by default, turn a part off for every worker:

- **Workers use your system prompt.** The **System Prompt** box and the attached system prompt files go to the worker after its own short introduction, together with the locale block, which tells it how to write dates and numbers. Verification workers also receive your team coding-style and review rules, as before.
- **Workers use skills.** A task can name the skills it needs; otherwise Codayak chooses them for the task's instructions the way it does for one of your messages, with at most one short model call and none when the closest match is clear. A name that is not one of your skills is ignored and the result says so. If skills cannot be chosen, the task runs without them and the result says so. A worker with skills is a specialist: it is kept in the pool, and a new task is given an unused worker only when that worker has the same skills.
- **Workers use lessons from Learning Memory.** The lessons that match a task's instructions are added to the task itself, under the same rules and within the same lesson budget as for your messages, and are never part of the introduction a worker keeps. Research and verification workers can also search the lessons themselves, read only, when they meet an error or an unfamiliar area. Workers never create, change or rate memories, and a lesson a worker is shown or finds does not count as one the main model used. With Learning Memory off, nothing is added and workers cannot search.

Each result names the skills its worker used. Each result also lists the tools the worker called and how many times. The main model is told when to hand a task over (reading many files or the web, checks that do not depend on each other, several questions at once, summaries of long material) and when not to (anything that needs the conversation's context, anything small, anything that changes a file). The list of workers it sees only changes when the prompt cache has lapsed or the conversation is new, so adding a worker never rewrites the saved prompt.

Each task has limits, under **Advanced**: **Offloaded tasks per call** (default 8; 1 to 64), **Offloaded task limit tokens** (default 0; 0 to 5,000,000, not counting what is read back from the cache) and **Offloaded task time limit seconds** (default 0; 0 to 3,600). 0 means no limit, so a task runs until it has its answer unless you set a limit or press **Cancel**. At a time limit you set, a task is asked to write its answer from what it has read. The number of tool rounds a task may run is the **Worker max tool-call rounds** setting under **Settings → Tools**, the same as for every other worker. A task that reaches a limit returns what it has, and the result says how to get the rest: send a follow-up with the same session, or raise the limit.

When a worker able to do verification is in the pool, the main model is asked to hand new code to it for an independent review before reporting the code as built: when the change talks to an outside service, protocol or file format, or adds more new source files than **New files before a worker review** under **Advanced** (default 5; 0 to 100; 0 turns it off). The review task names the files, the requirement and the outside documentation to check against, and the reply says what the review found. Nothing is sent automatically, and with no such worker nothing is said.

### Worker sessions

A worker keeps what it has read in a session. When a later task passes the session from an earlier result, the worker continues with everything it already read, as cached history rather than read again. A task with no session starts a new subject, and tasks that run at the same time always get separate sessions, so what one task read is never visible to another. A task that passes a session continues that worker with the skills it already has, whatever skills the task names, and the result says when they differ. Each kind of task has a fixed introduction and tool list, and what a worker is given (your system prompt and its skills) is the same for every worker with the same skills, so every task of that kind with the same skills on the same model starts on a prefix the provider has cached; the Anthropic, OpenAI, xAI and Google providers match a cached prefix by its content, so tasks of one kind on one model share it, and a self-hosted server keeps whatever its own server keeps. A session ends when you reset the conversation, when the repository changes (a worker kept for one-off background tasks is not ended by this), when its worker model is removed or disabled, and, when more than **Sessions kept** are open (default 16; 1 to 256), the one unused for longest. A worker is kept while its cache is warm and leaves once its cache is cold and it has been unused for **Session idle time minutes** (default 15; 1 to 1,440). A worker created for a background task, such as a check or a summary, holds no conversation: the next task of the same worker model takes it while it is idle and starts clean, so no task sees another's work. A worker's cache lasts five minutes or one hour, chosen by the same rule as the chat's, and the Worker Pool table's **Cache Hit Rate** shows the effect over what the worker has done. A follow-up task goes to the model that holds the session's cache when that model has a free place or frees one within **Wait for first choice seconds**; otherwise it runs on another model, which writes the session's history again, and the result says so. Every session of one kind of task on one model sends the same cache routing key, so a new session finds the introduction and tool list an earlier one cached. **Worker context limit percent** (default 60, from 30 to 90) sets how full a worker's context window may get before it starts to reclaim old results; it compacts harder 10 points above that and stops taking results 15 points above, never above the main model's own limits, so workers compact earlier than the main model. A worker saved by an earlier version keeps a value that differs from the model's details as its own. A session's cache is kept warm between two tasks only while the conversation that handed the work over is still running, under the same keep-alive limits as the chat; an idle worker is never pinged. Older work in a long session is trimmed at the same points, and by the same rules, as in your chat.

### Coming from an earlier version

If the toolbar said **Worker same as main**, you start with no workers and nothing changes. If you had chosen a worker model, it becomes your first worker, allowed to take every kind of task.

### When to use workers

- **Background tasks on lower-cost models** — your main chat can stay on the strongest model while workers handle background tasks.
- **Local models** — a self-hosted server can be a worker, and counts as free.
- **Quotas** — route background tasks to a different provider to stay under a rate limit.

---

## Help section

The ❓ icon opens an in-app reader for README.md, USER_GUIDE.md and EULA.md. **Take the Tour**, beside the document buttons, starts the guided tour again from the beginning.

- **Defaults to README**; the three header buttons switch between the README, this guide and the licence. The third-party licences open from the link at the end of the README.
- **← / → arrows** (top right of the document) step back and forward through in-document jumps — click a Contents link, read, then click **←** to return to where you were.
- **💾 Save…** copies the raw `.md` source. **🖨 Print** opens the print dialog (PDF or physical printer).
- **Theming** matches the app; print is forced light-on-white to save ink.
- If a document cannot be found in the installation folder, the reader says so instead of showing a blank page.

---

## Settings reference

### Resetting settings
The Settings page has three ways to reset:
- **Optimise My Settings** (top-right of the Settings page, left of Factory Reset) switches to Chat and puts a ready-made request in the message box without sending it, after anything you had already typed there, so you can add to it first. Codayak then reviews how you have been using it and recommends settings that lower your costs without lowering the quality of the work, explains each one and asks before it applies anything. A change is made only after you choose **Apply** in a window that lists each setting with its value now, the value proposed and the reason; **Cancel** leaves every setting as it is. It looks at the log of the last **Settings review days** (default 14, under **Settings → Tools → Advanced**) and works from figures, never from the log. It can change only settings that move cost or care, such as the response style, Self-verify, the tool-call round limit and the number of active skills; it cannot change keys, connections or accounts, and it cannot add a worker model for you, so it tells you to add one in **Settings → Worker Models**. No other tool can read Codayak's log folder.
- **Factory Reset…** (top-right of the Settings page) returns every tab to its defaults. It opens a window titled *Factory Reset* with four tick boxes, all ticked to begin with: **Remove all API keys & proxy details**, **Delete all learning memories**, **Reset the model catalogue to its shipped defaults** and **Reset coding style & PR review rules**. Untick any you want to keep, then choose **Factory Reset**, or **Cancel**. Use it to hand a machine over or to start again.
- Settings save as you work. A tick or a choice saves at once, a box saves when you leave it or press Enter, and closing the window saves a box you were still typing in. A server added, changed or removed under **Self-Hosted LLMs** is saved at once. A dialog that overwrites something, removes something or starts a paid run is never confirmed by pressing Enter; choose its button, and Escape closes it without a change. A number the box cannot hold, or two limits that are in the wrong order, is not saved: the box shows the saved value again and the line under the tabs says what the box accepts, for example *Fewest exchanges kept in full must not be higher than Most exchanges kept in full.* Every number box follows this rule, whole numbers and numbers with a decimal point alike, on every tab and in every dialog; the line reads *<Box> must be between <lowest> and <highest>.* or, for a box whose label ends with a unit word, *<Box> must be between <lowest> and <highest> <unit>.* (for example *Font size must be between 9 and 32 pixels.*) In the Factory Reset window, **Cancel** is the default button and **Remove all API keys & proxy details** also removes the saved test accounts and test databases and the MCP servers.
- **Per-tab resets** — every tab that has settings ends with a **Reset … to Defaults** button named after the tab, the last control on the tab: **Reset Memory to Defaults**, **Reset General to Defaults**, **Reset Tools to Defaults**, **Reset Audio Models to Defaults**, **Reset Trust Engine to Defaults**, **Reset Code Map to Defaults** and **Reset Hot Keys to Defaults**. Each resets only that tab; **Reset Audio Models to Defaults** keeps your API keys (use Factory Reset to remove keys) and **Reset Memory to Defaults** never deletes a memory. Beside them, **Reset Limits to Defaults** on Tools resets the limit profiles, DevOps has **Reset to Defaults** under each rules box, Skills has **Restore Built-in Skills** and Web Search has **Restore Defaults** for the Chrome switches. LLM Providers, LLM Models, Workers, Testing, Visual Models and Team Mode have no reset button. Each tab reset asks first, in a dialog titled with the button's own text (for example *Reset General to Defaults*): *General settings return to their defaults. This cannot be undone.*, with **Reset** and **Cancel** and no default button. Resets apply and save at once.

### Saving settings

Every control on every tab saves as you change it, so there is no **Save** button. A tick, a choice, a reset or an import saves at once; a text or number box, an API key and a keyboard shortcut save when you leave the box or press **Enter**; a slider saves when you release it. A number outside its range or a keyboard shortcut another command already uses goes back to the saved value; for a browser switch or a speech model that is not valid the reason is shown and nothing is saved until you correct it. Every save is acknowledged: the status line shows **Settings saved at HH:mm:ss.** in green, which fades after about four seconds, and a save that could not be written says so and what to check. The **LLM Models**, **Skills**, **Testing** and **Memory** tabs, the lists on the **Worker Models**, **MCP Servers** and **Self-Hosted LLMs** panels and the per-tool toggles on **Tools** save through their own controls in the same way.

### Settings files and older builds

Every Codayak on your machine — an installed copy, the Store edition, a second instance — shares one `coda-settings.json`. A setting a build does not know (added by a newer version) is carried through every load and save instead of being dropped. A newer build that finds its own settings missing from a file an older build wrote — for example your Azure voice list or self-hosted LLMs — keeps its values, says so in the status line (it reads that the settings were reloaded from an older build and names the settings that were kept), and repairs the file. Run one version at a time where possible.

### General
- **Theme** — Dark / Light.
- **Colour the title bar by Team Mode role** — on by default. On Windows 11 the title bar is pale blue while you lead a Team Mode session and pale yellow while you are a Specialist, with dark title text, so the windows are easy to tell apart. It takes effect at once and needs Windows 11.
- **Font size pixels** — one number, 9 to 32; 14 is the standard size. It sets the size of the text throughout Codayak: the chat, the message box, the System Prompt box and both file lists are exactly that size, and every other piece of text — the settings pages, the dialogs, the Tasks panel and the status bar — keeps its usual step above or below it, so 11 and 18 look clearly different everywhere. A value outside the range is put back to the saved one.
- **Response style** — two verbosity dials that nudge how concise or thorough replies are (they add a short style hint to the system prompt; they change length and tone, not what gets answered):
  - **Standard verbosity** — for normal on-screen replies. **Succinct** / **Concise** (default) / **Balanced** / **Detailed**. A profile that saved its choice before 1.8.0 keeps it. Each level says what the reply that ends a piece of work holds and how long it is, and the other guidance follows it. **Concise** gives the outcome first, what you must do next, what was not verified and where the detail is, in about 12 lines, with related items, caveats and test steps one line each and only those you must act on. **Succinct** holds the same things in the same order at half that size, about 6 lines, and what was not verified is never left out. The line figures guide the assistant and never cut a reply short. **Balanced** keeps that reply to about one screen. **Detailed** gives the full account. All four carry the Proportion guidance — match the weight of an answer to its likelihood and consequence, and lead with what matters most. When the detail does not fit, the assistant writes it to a document and links it.

  - **Speech verbosity** — for spoken replies, applied only while the read-aloud (🔊 TTS) toggle is on, where it takes over from Standard. **Succinct** / **Concise** (default) / **Balanced** / **Detailed**. All four keep replies in spoken English with no markdown; the difference is length and whether code or file contents may be read aloud — only **Detailed** reads them out, while the others describe them in plain words instead. **Concise** speaks two to three short sentences; **Succinct** speaks one, or two when you must do something.
- **Repository Backups → Retention days** — how long backups are kept (0 keeps them for ever); **Clean Up Now** runs the sweep at once, after you confirm in a dialog titled *Clean Up Backups* (*Delete all backup folders older than 7 days? This cannot be undone: the files in those backups can no longer be restored.*, with **Delete** and **Cancel**).
- **Context Window Pruning → Fewest exchanges kept in full** and **Most exchanges kept in full** — how many recent exchanges stay untouched, from 1 to 10 by default: the most while the window is at most half full, the fewest once it is at least 85% full.
- **Context Size Estimate → Local token estimate threshold percent** — the share of the model's context window, from 0 to 100 percent (50 by default), below which Codayak sizes a request on this computer instead of asking the provider, so sending starts sooner. Requests above that share, or with a large reply reserve, are still counted by the provider; 0 always asks the provider.
- **Embedding Model** — download status, a manual **Download Now** retry, advanced URL overrides for the shared on-device embedder (see [Learning Memory](#learning-memory)), and **Text embeddings kept**, how many embeddings stay in memory (default 1,000; 0 to 100,000; 0 keeps none).
- **Diagnostics** — **Debug logging** (**Enable verbose debug logging**), **Log retention days** and **Open Logs Folder**.
- **Reset General to Defaults** — resets just this tab.

### Tools
Per-tool / per-group toggles — the actual labels are: Web Search, Search Documents, Codayak Help Docs, Mermaid Diagrams, Document Creation, Coordinator, Research Panel, Image Generation, Office Documents, DevOps, Repository Tools, Code Quality, Database Execution, Browser UI Testing, Desktop UI Testing, Build and Test, Patch and Scaffold, Git, MCP, Backup and Restore, Delete and Move Files and Directories — plus **Max tool-call rounds** (default 250), **Worker max tool-call rounds** (default 25 — the per-worker ceiling for each Research Panel perspective or Coordinator file, kept tighter than the main limit because workers run in parallel), **Run wait seconds** (default 0, which waits until the app exits — how long RunProject waits for a console app when the model gives no limit; an expired limit never kills the app) and **GUI and web settle seconds** (default 10 — how long RunProject watches a GUI/web app before returning RUNNING), the context limits under **Advanced** — **Reclaim fill percent** (75), **Hard fill percent** (90), **Stop fill percent** (95; the three must be ascending, 30–99), **Checkpoint minimum reclaim tokens** (20,000; 1,000–1,000,000), **Search window lines** (60), **Whole-file read percent** (2), **Team rules size characters** (40,000; 4,000–200,000 — the largest part of each of the Coding Style Rules and the Pull Request Review Rules sent with each message; a longer block is cut at a complete line and the cut says how much was kept, and **Settings → DevOps** warns when the saved rules are over the limit) and **Worker style rules characters** (32,000; 6,000–200,000 — the largest part of the Coding Style Rules each Coordinator worker receives; rules longer than this end with a marker saying they were cut); see [Context protection and result limits](#context-protection-and-result-limits) — and the **Research Panel** box (**Worker perspectives** 0 to 10, the **Research requests** and **Design and requirements requests** tick boxes, and **Use without being asked**; see [Research panel](#research-panel)). Disabled tools leave the model's context entirely.

#### Git tools

The **Git** tool family lets the assistant see what changed in your repository without you pasting anything. **GitStatus** shows the branch, its upstream with the commits ahead and behind, the staged, unstaged and untracked files, and whether a merge or rebase is in progress. **GitDiff** shows the working tree against the index, the staged changes against HEAD, or what one branch changes against another; it can list only the files with their added and deleted lines, and it names a binary file instead of showing it. **GitLog** lists recent commits with their author dates as git stores them. **GitBranch** lists the branches and names the current one; with **Write to Repo** on it also creates a branch and switches to one. With **Write to Repo** on, **GitCommit** commits the files you name, or the files changed in this session; it never commits everything in the folder, never amends and never pushes.

A branch switch is refused while tracked files have uncommitted changes. A commit is refused during a merge or rebase, when there is nothing to commit, and when git has no user name and email; Codayak does not set them. Git does not back up files before a branch switch, because git itself is the safety net, and the repository map is refreshed after a switch. Push, pull, fetch, merge, rebase, reset, stash, tags and any other remote or history-rewriting operation are not available. A specialist working a delegated task can read but reports its change set to the leader instead of committing or switching. The tools need Git 2.23 or newer.

In a folder that is not a git repository, **GitDiff** with a path compares that file with the backup Codayak took before it first changed the file this session (set *latestBackup* for the most recent backup instead), and **GitDiff** without a path and **GitStatus** list the files Codayak changed this session with their added and deleted lines. Each result starts by saying it is a comparison with a Codayak backup, not git. A file Codayak has not changed this session has nothing to compare with, and the result says so. **GitLog**, **GitBranch** and **GitCommit** need git and say so.

**Git log default count** in **Settings → Tools → Advanced** applies (20; accepted range 1 to 500). A git command has no time limit; one that shows no activity for at least ten minutes (longer when it has already had long quiet spells) is stopped and the tool says what git was probably waiting on. The **Git** checkbox on the Tools tab turns the whole family off.

#### MCP Servers

Codayak is a Model Context Protocol (MCP) client. An MCP server is a separate program or web service that offers extra tools, such as a database lookup or a ticket system, which Codayak can then call like its own. Codayak reaches a program over its standard input and output (stdio) and a web address over Streamable HTTP, and uses a server's tools only. MCP tools are not offered to workers or to an unattended `codayak run`. Add one under **Settings → Tools → MCP Servers** with **Add**; **Edit** changes the selected server, **Remove** takes it out after you confirm with **Remove** or **Cancel**, and every change is saved and applied at once. **Test** in the form connects to the server and lists its tools without saving anything.

Choose how Codayak reaches the server in the **Connection** box. **Program on this computer** starts a program: give the **Program** (for example `npx`), its **Arguments**, one per line, an optional **Working folder** and **Environment variables** as `NAME=value`. **Web address** connects to a server that is already running: give its **Server URL**, an `https://` address, and optional **Headers** as `Name: value`. A server's tools join the tool list with names that start `mcp__`, then the server name, then the tool's own name, and they follow the **MCP** checkbox on the Tools tab and the **Enabled** box of each server.

**Permission prompt.** By default Codayak asks before each call to a server's tool and shows the server, the tool and the arguments. The window is titled *Allow MCP Tool* and its buttons are **Run Once** (run this call; ask again next time), **Run for This Conversation** (run this tool and every other tool of this server without asking until you reset the conversation) and **Do Not Run** (the default; Escape also means Do Not Run). MCP tools run outside Codayak, so **Write to Repo** does not apply to them; switch **Ask before each call** off only for servers you trust.

**Secrets.** Do not type a password or token into an environment variable or header. Register it with `/secret` and write `{{secret:name}}` instead, for example `Authorization: Bearer {{secret:github_token}}`. The placeholder is replaced only at the moment the connection starts; the secret itself is never saved in your settings or written to the log, and arguments shown in the permission prompt keep the placeholder.

**Limits.** Each is a setting. **Most tools per server** (default 100; 1 to 1,000) leaves out tools beyond the limit, and the server's status says so. **Start-up wait seconds** is 30 by default (5 to 300) and **Call time limit seconds** is 120 (5 to 3,600); both are in the server's form. **Allow summaries of long results** (off by default) lets a worker replace a long result from that server with a short summary; the full result stays available.

**Not supported.** Servers that need you to sign in through a browser, anything a server offers other than tools (such as resources or prompts), and web addresses that do not start with `https://`, except addresses on this computer.

### Testing
Test accounts and test databases, and the contact details Codayak may use when it tests for you, with **Add**, **Edit**, **Save**, **Remove** and **Set as Default** on each list. See [Settings → Testing](#settings--testing-accounts-databases-and-contact-details).

### LLM Providers

Each provider's key box has a **Get an API key** link that opens that provider's key page.

Per provider: **API key** (with a **Get an API key** link), **Discovery URL** (where **Fetch Latest** reads the model list from) and, for MiniMax, Moonshot and Zhipu, **Base URL**. **Microsoft (Foundry)** has an **API key** and an **Endpoint** instead: the address of your Foundry resource, for example `https://myresource.services.ai.azure.com`. Every Foundry resource has its own address, which is why Microsoft asks for one and the other providers do not. Codayak adds the rest of the address itself, so a pasted address that already ends in `/openai/v1` or `/mai/v1` works too. Nothing is listed under Microsoft until you run **Fetch Latest** or use **Add Model**. **Fetch Latest** under Microsoft lists the deployments of your Foundry resource, whatever the vendor, and nothing else: chat models go to **LLM Models**, speech models to **Audio Models** and image and video models to **Visual Models**, all under Microsoft. Embeddings are left out. Foundry's catalogue holds many more models than you have deployed: to use another one, deploy it in Foundry first, then run **Fetch Latest**, tick it and choose **Import Ticked**. The model id is the **deployment name** you created in Foundry, and a deployment **Fetch Latest** does not list is added with **Add Model**. If Codayak cannot read the deployments, it says so and lists nothing; check the Endpoint and key, or add the deployment with **Add Model**. Each chat model is sent the way its base model's vendor needs, even when you gave the deployment another name: Claude models through Anthropic's Messages route, GPT and Grok models and your own deployments through the OpenAI-compatible route, with the Microsoft **API key**. The direct **Anthropic**, **OpenAI** and **xAI (Grok)** providers always use their own API and key, so OpenAI direct and OpenAI through Microsoft work side by side. Your Anthropic account sign-in is only ever used with Anthropic itself. Speech and image models from OpenAI work through Microsoft; every other listed speech, image or video model is listed, and choosing it tells you that Codayak cannot use it through Foundry yet. Files you attach are read on this machine and sent as text. Server-side web search is not offered through Microsoft. Some Microsoft models, such as the MAI models, need access approved in Foundry before they answer; until then a send can report that the deployment was not found or that the key has no access. The default model is chosen on **LLM Models**; the provider, model and **Max tokens** are chosen on the toolbar. **A provider's key is entered here once** and is reused by its chat, image, video, and speech models.

#### Sign in with your Anthropic account

Use this when your organisation does not allow API keys and asks each person to sign in as themselves. Codayak then calls Anthropic with a short-lived token from your own sign-in instead of an API key.

1. Install the Anthropic CLI (`ant`) from Anthropic's documentation and check that it runs on this computer.
2. Open **Settings → LLM Providers**. Under **Anthropic**, set **Sign in with** to **Anthropic account**. The API key box is switched off.
3. Leave **Profile** blank to use the profile the CLI has active, or type a profile name. If the CLI is not on your PATH, enter its location in **CLI program**.
4. Click **Sign in**. Your browser opens on Anthropic's sign-in page; finish there with your passkey or security key. The line under the button then reads **Signed in to workspace** and the workspace name.

The line under the button reads **Not signed in** when nobody is signed in and **Anthropic CLI not found** when the CLI cannot be found. Choose **API key** to go back to a saved key.

Codayak asks the CLI for a token when it first needs one and keeps it in memory only. It never saves the token in your settings, conversations, exports or logs, and it never sends an API key while **Anthropic account** is chosen, even if a key is saved. If Anthropic refuses the token, Codayak asks the CLI for a new one and tries once more; if that fails too, the chat tells you to sign in again. Each Team Mode peer signs in with its own settings and its own account: no key or token is passed from one to another. If Anthropic refuses your saved API key and you are already signed in with the Anthropic CLI, Codayak sends that request again with your account sign-in, uses it for the rest of the session and says so once in the chat; your saved settings do not change, so choose **Anthropic account** to make it permanent. When you are not signed in, the error adds where to choose **Anthropic account** and sign in, and the chat asks once per session in a window titled **Anthropic sign-in**: **Sign in now** opens your browser and then sends your message again.

#### Self-Hosted LLMs

Run a model on your own machine (or a server you control) and use it exactly like a cloud provider. Scroll to **Self-Hosted LLMs** at the bottom of **Settings → LLM Providers** — you can add **any number** of servers, each with its own API format. When you remove an endpoint, its models leave the model list with it, and Codayak also removes models left behind by endpoints that no longer exist when it starts.

1. Click **Add**. The **Self-Hosted LLM** form opens with nothing filled in. Enter a **Name** (for example *Ollama – workstation*), the **Server URL** (a host and port such as `localhost:11434`, or a full root URL) and the **API format**. **API key**, **Context window tokens**, **Test time limit seconds**, **Reply time limit minutes** and **Default model** are optional, and **Enabled** is ticked. Click **Save** to save the server. **Edit** reopens the form for the selected server and **Remove** takes it out of the list after you confirm with **Remove** or **Cancel**.
2. Click **Test**. It sends a short test message and reports **OK**, the HTTP status, *connection refused* or a timeout, naming the address it used. A timeout is not a verdict: the server may still be loading the model.
3. Click **Fetch Models** to list what the server offers. Pick a **Default model**. Where the server reports it, Codayak also reads each model's real context window and shows it on the endpoint's row, for example `window: 256k`.
4. The server is saved at once. It now appears in the **Provider** list on the chat toolbar, and in the **Provider** list when you add a worker model, under its Name, with its models beneath it.

To find a server instead of typing its address, click **Find Servers…** in the form. Codayak looks on this computer and, while **Scan network** is ticked, on your local network, and fills in the connection for the server you pick. **Scan network**, **Discovery ports** (11434, 1234, 8000, 8080 and 5000 by default) and the **Advanced** section that holds the time and range of the search sit on the Self-Hosted LLMs list under **Settings → LLM Providers**, not in the form.

Enter the **Server URL** the product documents — Codayak adds the path for you. You may also paste a full endpoint URL (for example one ending `/chat/completions`); the ending is removed.

| Server | Server URL to enter | API format |
|---|---|---|
| **Ollama** | `http://localhost:11434` | *Ollama native* when you want Codayak to set the context size (see the Ollama notes below), or *OpenAI Chat Completions* |
| **LM Studio** (start its local server) | `http://localhost:1234/v1` | *OpenAI Chat Completions* |
| **vLLM** | `http://localhost:8000/v1` (use your host and port) | *OpenAI Chat Completions* |

llama.cpp's server, LocalAI and text-generation-webui also speak *OpenAI Chat Completions*. The **API format** list offers five choices: *OpenAI Chat Completions* (Ollama's OpenAI-style route, vLLM, LM Studio, llama.cpp and LocalAI), *OpenAI Responses*, *Ollama native*, *Anthropic-compatible* and *Google-compatible*. The last three, and *OpenAI Responses*, are for servers and gateways that speak those formats.

- **API key** is optional; most local servers need none.
- **Context window tokens** — leave it blank to use each model's own value (read by **Fetch Models**), or **32,768 tokens** when the model is unknown — the row then reads `window: 32k (assumed)` and the log records a warning. Set it to what the server really runs with — for Ollama, its `num_ctx` — so Codayak budgets prompts to fit. A self-hosted LLM's **Max tokens** defaults to the smaller of 8,192 and a quarter of the window, and can never claim more than half of it.
- **Reply time limit minutes** — how long a chat request may wait for this server's reply before Codayak stops it. It is set per server, from 1 to 240 minutes, and is **10** when blank. Raise it for a large model on a computer without a graphics card, where a long prompt can take more than 20 minutes. A request that reaches the limit is not sent again, and the chat says the model did not answer within that many minutes. A change applies to the next request.
- **Ollama notes.** The OpenAI-style `/v1` route cannot carry Ollama's `num_ctx`, so Ollama silently cuts a long prompt at the model's own default context. With *Ollama native*, Codayak sends `num_ctx` for you — the **Context window tokens** value you set, or 32,768 when it is blank (it does not send a figure it has only read from the model list). A very large `num_ctx` makes Ollama allocate a correspondingly large cache and can make a big model slow to answer or push it onto the CPU, so set **Context window tokens** to what your hardware can run. With every tool enabled the tool definitions alone take roughly 50,000 tokens, so Codayak sends a smaller request when they would not fit (see [Compact prompt for self-hosted models](#compact-prompt-for-self-hosted-models)). A request that cannot fit is refused with a `[Context budget exceeded …]` notice rather than sent.
- **Enabled** off hides the endpoint from every picker without deleting it.
- If a model does not support tools, Codayak retries the request once without them and remembers that for the session, so plain chat still works.
- Older setups that pointed the MiniMax, Moonshot or Zhipu **Base URL** at a local server are moved into a self-hosted LLM automatically the first time this version starts; the vendor's Base URL — and its model Discovery URL, if that pointed at the local server — goes back to its default.
- **A provider that is not available never breaks a send.** If the selected provider cannot be used — an endpoint you removed or disabled, or a settings file shared with an older Codayak that does not know it — Codayak falls back to the first provider that has a key (Anthropic, then OpenAI, Google, xAI, the other cloud providers, then an enabled local endpoint) and the status line says `Provider '<key>' is not available in this build — using Anthropic`.

#### Compact prompt for self-hosted models

A small model, or one on a computer without a graphics card, can be slowed or stopped by a long request. Codayak measures what every request carries before your message: the system prompt and the tool list. When that would fill more than a set share of the model's context window, the conversation switches to the compact prompt:

- A small set of core tools is sent: reading and searching files, writing files, build and tests, and web search. Each tool has a one-line description. The task list tools load when a message asks for a task list.
- Before each of your messages, Codayak also loads the tools that best match it.
- The coding style and review rules are sent in short form.
- Every other tool is one step away. The model calls **FindTools** with what it needs to do, and the best matches are loaded for its next step. Asked for the team rules, **FindTools** returns their full text. A tool the model calls without having it is loaded at once and the model is asked to call it again.

No tool is switched off. The switch is made once, stays for the conversation, and **Reset Session** ends it. Hosted models are not affected.

Set it on **Settings → Code Map → Self-Hosted Models**: **Compact prompt window percent** (default 10, from 5 to 100; 100 never switches). The tools loaded for a message are chosen by how well they match it, so no count needs setting.

### LLM Models
The chat model catalogue — per-provider models and the default. A model hidden in an earlier version is shown again.

**Fetch Latest** is a review-first process: it pulls the provider's `/models` list, classifies each model (definite image/video/speech families to their tabs, the rest defaulting to Chat), checks each new chat model with a short request, then shows **every model in a review window** — classification (editable per row), the check result, and a recommended action. Each row has one plain sentence saying what the check found, and a model your key cannot use starts unticked; adjust anything you disagree with — **Select All** and **Select None** tick or clear every row — then **Import Ticked**. **Cancel imports nothing.** The provider's image, video, and speech models are imported by the same fetch and appear on the **Visual Models** / **Audio Models** tabs — see [One fetch, three tabs](#one-fetch-three-tabs). When it ends, one line says what was added, for example *Added 2 new Anthropic models.* or, when there was nothing to add, *No new Anthropic models released since 22/11/2026.* Clear the *Fetch models from* date to fetch everything. When a provider gives no release date for a model, Codayak uses the date from the model table that ships with Codayak; a model whose date is not known anywhere is still offered, and its row says *Release date unknown.* A model the provider says is no longer available is not offered, and the line says how many were left out, for example *3 were left out because Google says they are no longer available.* Models already in your list that the provider no longer offers — providers stop listing a model when they retire it — are named in one question, **Remove** takes them all out, and the line says what was removed or kept; a model still in use (the toolbar model, a worker, or the image model) is kept and named so you can choose another first. Fetch Latest then looks up the details of the models it added, quietly and without asking; the models already listed are not looked up again. If a provider says it is limiting requests for your key, the fetch stops asking that provider and the line says *Google is limiting requests for this key right now. Try again later.* The models already listed are kept.

**Refresh Model Details** checks the models already in the catalogue: each chat model gets a minimal live call and every other model is checked against the provider's own model list, then details and prices are updated. A model that no longer answers is never deleted or moved without your say: it is shown in the *Models That No Longer Answer* window (see *Refreshing model details*). Because the Audio and Visual tabs are views over this one catalogue, applying the review updates the LLM Models list, the TTS/STT provider drop-downs and the image/video provider drop-downs together.

**Delete Older Than** deletes models released before the date in the box beside it. **Scope follows the provider drop-down**: with a provider selected only its models are swept; with none selected the sweep covers all providers. Models with no known release date are always kept, and a provider's active default is never deleted.

When a live check cannot tell for certain whether a model works, it is recorded as *no verdict* and left in place — a stale entry in the list is better than being invited to delete a model that works.

Above the list, at its right edge, **Select All** / **Select None** (one toggle button) and **Delete Selected** act on the rows you tick; **Delete Selected** asks first, in a dialog titled *Delete Selected Models* with **Delete** and **Cancel**.

A model that is in use (the toolbar model, a worker's model or the image model) is never deleted. Deleting it on its own says what uses it; **Delete Selected**, **Delete Older Than** and the reviews after a Fetch or a refresh keep it and name it. Choose another model there first, then delete it.

**Several instances, one catalogue.** The catalogue (`models.json`) is merged, never simply overwritten, when more than one Codayak runs: a model another instance imported is kept (the newest entry wins) unless you deliberately removed it here, and the log notes how many models another instance added were kept instead of being overwritten. Models you import with **Fetch Latest** are marked as yours and are never pre-ticked for deletion by **Refresh Model Details**.

### Worker Models

The lower-cost models that run background tasks. The tab holds the **Worker Models** list with **Add**, **Edit** and **Remove**, the **Worker selection policy**, an **Advanced** section for the worker limits, and the **Model Prices** table with **Refresh Model Details**. See [Workers](#workers).

### Web Search

The **Search provider** drop-down chooses the back end `SearchInternet` uses to find result pages. Providers are listed in this order:

| Provider | What you need | Notes |
|---|---|---|
| **LLM Provider** | Nothing extra — uses your chat provider's own server-side web search | Available when the chosen LLM provider offers native search (Anthropic, OpenAI, xAI, Google) and has a key. Two extra pickers let you **Search with** a different keyed provider than you chat with (**Same as chat provider** by default) and pick its **Model** (**Provider default** by default). If no keyed provider offers search, the panel says so and disables the pickers. *Image search is not available through the LLM Provider.* |
| **Serper** | One API key | Google web and image results. The default when your LLM provider has no search of its own. |
| **Tavily** | One API key | A search API built for AI assistants; returns a short generated answer alongside its results. |
| **SerpAPI** | One API key | Google results, including the **AI Overview** when Google shows one — Codayak surfaces it first in the results, labelled by source. |
| **Brave** | One API key | Web and image results from Brave's own independent index. |
| **Microsoft Web IQ** | One API key | Web and image results from the Bing index. Each result comes with the passages of the page that answer your question, so Codayak does not open the page itself: a site that refuses automated browsers no longer blocks the answer. Get a key from the Web IQ portal; it needs an Azure account. |

Each key-based provider has a **Get an API key** link to its key page. The **Status** line reads **Configured** when the selected provider has what it needs, otherwise **Not configured — add a key**. After its retirement date, Google Custom Search shows a message that it was retired and that you should choose another provider. Below the provider panel: optional proxy configuration, the *Block Rate* readout, the **Offscreen browser** toggle, the **Open websites without asking** toggle (off by default: when on, Codayak opens any website in its test browser without asking first; sites on this computer and your local network never ask), the **Browser Testing** settings (**Chrome switches**, **Navigation timeout seconds** — see *Browser and desktop testing settings* under [Tools](#tools)) and the result counts (**Web results**, **Image results**).

**Google Custom Search (legacy).** Google's Custom Search JSON API is closed to new customers and is retired on **1 January 2027**. It appears in the drop-down only if you already have a Google key or engine ID saved (so you can keep using it until then, or clear the old credentials); a fresh install never sees it, and the Welcome window never offers it. Every search through it carries a retirement note, and from the retirement date it refuses to run and tells you to choose another provider. The first search attempted with it after that date also opens, once per session, a dialog titled *Web Search Provider Retired* that offers **Open Settings**, the default, and **Not Now**.

### Audio Models
Provider selectors (TTS, STT) — which list the dedicated speech providers **plus** the LLM providers' audio models from the catalogue (`OpenAI: gpt-4o-mini-tts` etc., key-filtered; selecting one pins that model) — the dedicated speech providers' own keys and tuning, Meeting Assistant settings, and Conversation Mode tuning. Audio is always a deliberate user selection; there is no agent-choose option. Each voice picker has **Fetch** and **Test Voice** buttons — see *Status lines and voice pickers* under [Speech](#speech-tts-stt-conversation-mode). Each **Speech recognition model** box is an editable list of that provider's speech recognition models; see *Speech recognition models* under [STT (dictation)](#stt-dictation).

### Visual Models
The **Default Provider** section (**Image provider** + **Video provider**, key-filtered, defaulting to *Let Codayak choose*), then the model sections: Stability AI (own key/model/style) and **LLM Provider Models** (**Image model** + **Video model** drop-downs, catalogue-driven and key-filtered; provider keys come from LLM Providers), **Generation timeout minutes** for slow video jobs (default 15, range 1 to 240; the shortest wait, which longer videos extend) and, under **Advanced**, **Model summary characters** (default 2,400, range 200 to 20,000), which sets how much of each model's details the assistant receives when it picks a model, **Video wait seconds** (the seconds added for each second of video, default 60, range 0 to 600), **Analysis wait seconds** (the seconds added for each minute of footage, default 30, range 0 to 600) and **Stuck transfer seconds** (default 300, range 30 to 3,600), with **Reset Advanced to Defaults** beneath them; image editing support is discovered by **Fetch Latest** and shown beside each image model. **Remove** beside the **Image model** and **Video model** drop-downs (and beside the voice and speech recognition models on **Audio Models**) removes the selected model from the list after you confirm in a dialog titled *Remove Model*: *Remove <model> from the list? Fetch Latest can add it again.*, with **Remove** and **Cancel**. The choice moves to the next model in the list first, so a model in use is never removed from under its setting, and the change is saved at once.

### DevOps
ADO + GitHub connections (multiple per platform, one active each), plus the team-wide Coding Style and PR Review rules. See [DevOps integration](#devops-integration).

### Skills
Named instruction documents the assistant loads on demand when the task matches their description. See [Skills](#skills).

### Code Map
Source-code-map skeleton threshold (always applies), the compact prompt settings for self-hosted models, plus the working-set limits, pausing a tool after repeated failures and the Coordinator project-state switch. See [Repository intelligence](#repository-intelligence).

### Settings tab layout

The tabs are grouped by purpose, left to right:

| Tab | What it holds |
|---|---|
| **General** | Appearance, response style, repository backups, context window pruning, context size estimate, embedding model and diagnostics. |
| **Tools** | Per-tool enable/disable toggles (including **Office Documents**), the tool-round limits, the **Formatting** level for each of four kinds of file, the RunProject waits, the **MCP Servers** list, the **Tool use limits** with **Advanced**, and the **Research Panel** box. |
| **Testing** | Test accounts (login, password, MFA code, recovery codes), and test databases — read-only unless you untick **Read-only**, and usable without asking when you tick **Without asking** — and **Database search wait seconds** (default 15, range 3–120), how long **Find Databases…** waits for a server. |
| **LLM Providers** | API keys, discovery URLs, and base URLs for every chat provider, plus **Self-Hosted LLMs**. **This is where a provider's key lives** — the model tabs below reuse it. |
| **LLM Models** | The chat model catalogue: Add Model, Delete Selected, Delete Older Than, Fetch Latest and Refresh Model Details. Lists **chat models only**. |
| **Worker Models** | The lower-cost models that run background tasks: the **Worker Models** list (Add, Edit, Remove), the **Worker selection policy**, **Advanced** limits and the **Model Prices** table. See [Workers](#workers). |
| **Audio Models** | Speech configuration. The TTS/STT drop-downs list the dedicated providers (Deepgram, ElevenLabs, AssemblyAI, Azure — own keys and tuning) plus the LLM providers' audio models from the catalogue (OpenAI and Google models use the key from LLM Providers; models come from the LLM Models tab, and **Fetch** beside Voice loads the voices for the selected model). An **Advanced** section holds the two dictation limits (**Failed chunks before dictation stops**, default 3, range 1–100; **Dictation hold milliseconds**, default 2,500, range 0–60,000), and the **Meeting Assistant** section has its own **Advanced** section for the nine limits listed under [Audio sample rate and other Meeting Assistant settings](#audio-sample-rate-and-other-meeting-assistant-settings). |
| **Visual Models** | Image and video. Provider selection at the top (Default Provider — key-filtered, 'Let Codayak choose' default); model selection below (Stability AI, LLM Provider Models). |
| **Web Search** | Search provider (LLM Provider, Serper, Tavily, SerpAPI, Brave, Microsoft Web IQ) and its key, proxy, page-fetch limits and **Browser Testing** (Chrome switches, navigation timeout). |
| **Skills** | On-demand instruction documents; the **Enable skills** master switch (default on); per-skill **Enabled** and **Always apply**; **Allow Codayak to propose skills** (default off; has no effect while Enable skills is off); an **Advanced** section for the eleven matching settings. |
| **Memory** | Learning Memory configuration and the memory browser. |
| **Trust Engine** | Self-verify eagerness, default depth, **Warn above tokens**, self-correction (**Fix and verify again automatically**, **Rounds**, **Fix down to**), audit toggles, coverage, smoke scripts, the Coding Style Rules status and **Advanced**. |
| **DevOps** | Azure DevOps / GitHub connections, coding-style and PR-review rules. |
| **Code Map** | Source-map skeleton threshold plus the opt-in repository-intelligence machinery. |
| **Team Mode** | Your persona (name and avatar), listening port, and whether Codayaks on your network find you. |
| **Hot Keys** | Keyboard shortcuts. |

### One fetch, three tabs

A provider's `/models` endpoint returns chat, image, video, and speech models in a single response. **Fetch Latest** (on the LLM Models tab) keeps them all, tagging each with its **modality**, so the same fetch populates LLM Models, Audio Models, and Visual Models. Consequences worth knowing:

- Non-chat models **do not appear in the LLM Models tab** or the toolbar model drop-down — they cannot answer a chat completion, so offering one would only produce a model you could select and then fail to use.
- The LLM-provider lists on the Audio and Visual tabs have **no API key field**: each model uses its provider's key from **LLM Providers**.
- Dedicated single-purpose providers (Stability, Deepgram, ElevenLabs, AssemblyAI, Azure Speech) are **not** LLM providers, so they keep their own key and tuning sections.

### Keeping the lists clean

A fetch imports whatever the provider advertises, which can include models your key can't use. Both cleanup tools live on the **LLM Models** tab and cover **every** model type, including the ones shown on Audio Models and Visual Models:

| Button | What it does |
|---|---|
| **Refresh Model Details** | Checks that each model still answers, then updates its details and prices. With no provider chosen it covers every provider that has models; with one chosen, that provider only. It never adds models; Fetch Latest does. The check: it covers every model for the chosen provider, by the method appropriate to each. **Chat** models get a minimal live call (a listed-but-uncallable chat model is common). **Image, video, and speech** models are checked against the provider's own model list instead — invoking them would be slow and would use your provider credit, whereas vanishing from the provider's catalogue is the signal that matters and is free. Models that did not answer are shown in the *Models That No Longer Answer* window, each with a choice of **Remove from my list** or **Keep** (or **Move to** the kind it answers as, or **Keep as chat**); **Apply** carries the choices out and updates all three tabs together. |
| **Delete Older Than** | Deletes models released **before** the date in the box beside it, at the right of the first row. That date is separate from the *Fetch models from* date that Fetch Latest uses: Fetch Latest adds models released on or after it, and clearing it means no date limit. *Fetch models from* starts at one month before today each time you first open the tab in a session, and you can change or clear it. *Delete Older Than* always starts empty, so a delete never begins with a date you did not choose. Scope follows the provider drop-down (selected = that provider only; blank = all providers). Models with **no known release date are always kept** — an unknown date isn't evidence of age — and a provider's **active default is never deleted**. Confirms first, listing what will go, in a dialog titled *Delete Older Models* with **Delete** and **Cancel**. |

Both fail safe: if the provider's model list can't be read (bad key, offline, outage), every model comes back as *no verdict* rather than being offered for deletion en masse.

### Refreshing model details

Codayak paces this refresh itself — how many providers, pages and models it works on at once, and how long a model that answered or a detail no page published is left before it is looked at again — so there is nothing to set. A model that answered a real request in the current session is also left out of the check.

**Refresh Model Details** also looks up the context window, output limit, abilities (tools, structured replies, images, PDF), release date and prices of the selected provider's chat models. **Fetch Latest** looks these details up by itself for the models it adds, and for no others. While it runs, a progress block above the list shows a bar that moves as each model finishes each step, the models done of the total, the provider and model being worked on, the step (*Checking it answers*, *Reading the provider's list* or *Looking up prices on the web*) with what that provider is doing, such as *xAI: reading page 2 of 3*, how many models were updated, unchanged and not found, and a **Cancel** button that stops the refresh at once; what was found before you cancel is kept. When the run ends or is cancelled, a line takes the place of the block and stays until the next run, for example *Refreshed 44 models: 12 updated, 30 unchanged, 2 not found.* or *Refresh cancelled after 18 of 44 models. What was found is kept.* Providers are worked on at the same time, and each provider's rows are updated as it finishes without moving the list or taking the keyboard focus. Models that did not answer when checked are shown at the end in one window titled *Models That No Longer Answer*, grouped by provider, and only when there is something to review. Each model has one plain sentence for the reason (*Anthropic says this model no longer exists.*, *Your OpenAI key does not have access to this model.*, *This is an image model, not a chat model.* or *It did not answer in time. It may be temporarily unavailable.*) and a choice of two: **Remove from my list** or **Keep**; for a model that answers as another kind, **Move to image models** (or the kind it answers as) or **Keep as chat**, with a box to pick the list. A model that no longer exists, or answers as another kind, starts on Remove from my list or Move; a model your key cannot use, or that did not answer in time, starts on Keep. The provider's own text is in the tooltip of the row. **Apply** carries out the choices and the result line says, for example, *Removed 1 model. Kept 0.*; **Cancel** changes nothing. Nothing is deleted or moved without that review. The result line has a tooltip that lists the models not found, grouped by provider.

Before **Refresh Model Details** starts a refresh that can take a while, a prompt shows how many models and providers the refresh covers, says that it can take a few minutes and that you can keep working while it runs, and offers **Continue** and **Cancel**. It appears for every refresh that also looks up the internet and for every refresh of more than one provider. **Fetch Latest** never shows it. A refresh of one provider's own list only starts at once. The refresh runs in the background: it never opens or shows a window and never takes the keyboard focus. Pages are read by a plain request, and a hidden browser is used only for a page that cannot be read that way; it closes when the run ends. A detail that a provider's pages do not state is remembered as not published and is not searched for again for 30 days; hold **Shift** while you press **Refresh Model Details** to search for every missing detail again. A model that answered the check within the last 7 days is not checked again. When the run ends while Codayak is not the active window, its taskbar button flashes and the review opens when you return.

Only one **Fetch Latest** or **Refresh Model Details** runs at a time, started from either tab. While one runs, the buttons that start another are off and their tooltip reads *Wait for the current run to finish.* A detail that **Refresh Model Details** found, from the provider or from a web page, is kept when Codayak starts again; a value Codayak ships replaces it only in a release whose model list is newer than the day the detail was found. A detail that no page states is remembered as *not published* only after every step of the search for it has been tried, and the next full search asks again. In the review of models that no longer answer, **Cancel** is the default button and Escape closes it, so Enter never removes models.

The **Model Prices** table on **Settings → Worker Models** has **Refresh Model Details** at the right of its heading, with the same progress block and result line, and refreshes every loaded model. The table lists Model, Provider, Input, Output and Suited to, most expensive first. A price that is missing shows *not known*; its tooltip says Refresh Model Details looks it up. A worker follows its model's refreshed price, context window, abilities and rating, except for a detail you set yourself in the worker form. A **retiring** mark shows beside a model on the LLM Models tab, as it does in the Model Prices table. A price found only on a site that is not the provider's own shows the number only; its tooltip says which site it came from. A model with at least one detail you edited shows **user edited** in yellow after its other details, with a tooltip that lists the edited details; the Model Prices table shows the same mark after the model name.

A model with a detail you edited is marked **user edited** on the LLM Models list and in the Model Prices table, so you can see which models Codayak will ask about. Nothing is overwritten without your answer.

One rule applies every time new details arrive, whether from **Refresh Model Details**, from **Fetch Latest** or from an upgrade that corrects the details Codayak ships:

- A detail you never edited is updated without asking. A detail counts as edited only when you changed it in the model's Edit window; a value that merely differs from Codayak's own table is not an edit.
- A detail you edited is never changed without you. All such changes open in **one** window titled *Update Model Details*: the model, the detail, your value, the value found and where it was found, with a tick box on each row. **Update Ticked** replaces your value in the ticked rows; **Keep Mine** keeps your value in every row. A change you keep is not offered again unless the value found changes. The summary opens only at the end of a **Refresh Model Details** or **Fetch Latest** run that you started, and only when a value found differs from a detail you edited; it never opens when you open a tab or start Codayak. Its sentence reads: *These details were edited by you and differ from what was found. Tick the ones to replace with the found value.* Differences left by an upgrade wait and are included the next time you refresh or fetch; nothing is overwritten meanwhile.

Details come from the provider's own model list, then Codayak's own table, then the web. With **Search providers and the internet** ticked (the default), Codayak reads the provider's own pricing and models pages first, then the provider's API reference or announcements, then up to two other reputable sources. A value is used only when the page shows it. A value found only on a page that is not the provider's own is used, its tooltip names the site, and it is replaced as soon as the provider's own page confirms it. Forums and social sites, such as Reddit, X, Hacker News, Facebook, LinkedIn, YouTube and Medium, are never read as a source. The page that answered is remembered and read first next time. The web lookup needs a web search set up in Settings; without one, the result line says so and the other sources still apply. With the box unticked, details come from the provider's own model list and Codayak's model list only.

Where a price depends on prompt size or changes on a date, the table shows the base price and the tooltip gives the rest; a price change on a stated date is applied by the first refresh on or after that date. Where a provider charges less than its list price, the price actually charged is shown and the tooltip gives the list price. A model its provider is retiring stays listed, marked with the date in its tooltip.

### Memory
The full Learning Memory configuration. See [Learning Memory](#learning-memory).

### Trust Engine
Every control on the tab, by section and exact label. See [Trust Engine](#trust-engine-verification) for what each one changes. The defaults suit most work, so change a value only when a report says it reached that limit. A judge is the model call that checks a change against your requirements.

| Section | Control | Default | One line |
|---|---|---|---|
| Self-Verification | **Self-verify** | Conservative | How readily the assistant starts a verification on its own: User Prompted, Conservative, Standard or Pedantic. You can ask for a verification at every setting. |
| Depth | **Default depth** | Light | Tier used when a call names none — Light / Balanced / Deep. |
| Depth | **Go one depth deeper after a failed check** | On | The automatic check runs one depth deeper than the default after a check that failed, and returns to the default after a clean one. |
| Advanced | **Session history size** | 50 | How many Trust runs are kept: the session's runs for the trend line and for choosing the depth of the next automatic check, and the repository's completed checks for a later chat to reuse. Accepted range 5 to 500. |
| Advanced | **Warn above tokens** | 250,000 | Tokens above which a check tells you in the chat that it will use a lot of them and that Cancel stops it. The check goes on unless you cancel. 0 turns the notice off. Accepted range 0 to 100,000,000. |
| Advanced | **Ask before a large check and wait for my answer** | Off | On: a check above **Warn above tokens** asks whether to run and waits for **Run** or **Cancel**. Off: the chat says so and the check goes on. |
| Self-Correction | **Fix and verify again automatically** | On | The assistant fixes what the report lists and verifies the same change again. |
| Self-Correction | **Rounds** | 3 | How many times it may fix and verify the same change, 1 to 5. |
| Self-Correction | **Fix down to** | High and above | The lowest severity it fixes: Gate failures only, Critical and gate failures, High and above, Medium and above or Low and above. |
| Advanced | **Chat report length lines** | 80 | Longest chat report; 0 uses the default. Accepted range 0 to 10,000. The report file keeps everything. |
| Audit and Reporting | **Keep a report file for every verification** | On | Saves the full report as a `.txt` in the `.coda/verification` folder of the repository. |
| Coverage | **Coverage threshold percent** | 70 | Minimum changed-line coverage before a finding is raised (Balanced and Deep). |
| Coverage | **Treat coverage below the threshold as a gate failure** | Off | On: below the threshold fails the coverage check and the run is NOT VERIFIED. |
| Coverage | **Collect changed-line coverage on scoped runs** | On | Off: the report says coverage was not collected and the tests run at full speed. |
| Coverage | **Collect coverage when no changed files are listed** | Off | Instrument every assembly on a whole-repository run. |
| Coverage | **Longest file measured lines** | 3000 | Files longer than this are not measured at Light and Balanced; 0 removes the limit; Deep measures every file. |
| Smoke Scripts | **Run feature smoke scripts** | On | Balanced runs the scripts for touched screens, Deep runs all; off leaves the launch smoke but drives no script. The scripts live in the `.coda/smoke` folder of the repository. |
| Advanced | **Conservative: source files changed before verifying** | 5 | At Conservative, the full automatic verification runs after a turn changes at least this many source files (1 to 100); a smaller change gets a build and test run that costs no tokens. An earlier setting of 3 moves to 5 once. |
| Advanced | **Judge answer share percent** | 50 | The share of a judge model's longest answer one call may be sized to fill; a longer checklist is split into more, smaller calls. 0 uses the default. Accepted range 0 to 100. |
| Advanced | **Judge call time limit minutes** | 4 | How long a judge call of ordinary size (up to about 50,000 tokens) may run before it is stopped. A larger call is given proportionally more time, so a call of 400,000 tokens at the default may run about 32 minutes. When a call is stopped the report names this setting. Accepted range 1 to 120. |
| Advanced | **Judge retries** | 1 | How many times an unreadable judge answer is asked for again before its checks are reported as not assessed. 0 never retries. Accepted range 0 to 5. |
| Advanced | **Judge context lines** | 3 | How many unchanged lines each judge is shown on each side of a change, with the name of the procedure or method it sits in. 0 sends the changed lines alone; the highest value is 200. |
| Advanced | **Whole file size tokens** | 6000 | Changed files up to this size are checked against your requirements in full; larger files are checked by their changed sections. Accepted range 1000 to 50000. |
| Advanced | **Outline lines** | 80 | For larger files, how many lines of outline are sent with the changed sections so the check can see how the file is organised. Accepted range 20 to 500. |
| Advanced | **Places per rule** | 10 | A rule that reports more places than this collapses to one line to consider, naming the rule so it can be tuned. 0 uses the default. Accepted range 0 to 100,000. |
| Advanced | **Things to fix per level** | 10 | How many items each of Critical, High, Medium and Low lists before the card points to the report file. 0 uses the default of 10. Accepted range 0 to 500. |
| Advanced | **Outdated majors for a finding** | 1 | Major versions behind the latest release at which a package is reported as a Medium finding. Accepted range 0 to 1,000; 0 uses the default. |
| Advanced | **Outdated majors for High** | 5 | Major versions behind at which an outdated package is a High finding. Accepted range 0 to 1,000; 0 uses the default. |
| Advanced | **Report minor and patch updates** | Off | List a package that is behind only by minor or patch versions as a Low suggestion. |
| Advanced | **Check transitive packages** | Off | Also check packages pulled in by other packages, as Low suggestions. |
| Advanced | **Referenced documents** | 5 | Most documents named in a request that the Trust report reads as part of the specification (0 to 20; 0 reads none). A request that names more says how many were left out. |
| Advanced | **Referenced document length characters** | 60,000 | Most characters read from each named document (1,000 to 200,000). The specification notes how much of a longer document was read. |
| Advanced | **Requirement extraction continuations** | 4 | Further reads allowed to finish the requirement list of a long specification whose first read was cut off. Each read stops early when it adds nothing new. 0 never continues. Accepted range 0 to 20. |
| Advanced | **Automatic run file limit** | 100 | The largest change list an automatic verification after a build checks at the chosen depth. A larger change list is checked one depth level lower, and the report header says so. 0 turns off the file-count rule; a run with no change list is still checked one depth lower. Accepted range 0 to 100,000. |
| Advanced | **Grade drop for a finding points** | 10 | Points a changed type's flexibility grade must fall before the report raises a finding; smaller drops appear only in the grade table. Accepted range 0 to 100. |
| Advanced | **New type grade floor** | 50 | The lowest grade a new type may have without a finding. A higher floor holds new code to a stricter design. Accepted range 0 to 100. |
| Advanced | **Dependants for a severity step** | 5 | How many other types must depend on a type before its findings are reported one severity step higher. Accepted range 0 to 100,000. |
| Advanced | **Index file limit** | 20,000 | The most source files read when the repository index is built. Files beyond it are not indexed, and the report says so. Accepted range 1 to 1,000,000. |
| Advanced | **Index file size limit KB** | 1,024 | The largest source file the repository index reads. A larger file is skipped, and the report says so. Accepted range 1 to 1,048,576. |
| Advanced | **Type rows listed** | 12 | The most per-type rows a report's grade table lists. The summary still states the full count. Accepted range 1 to 1,000. |
| Advanced | **Baseline worst types** | 10 | How many of the lowest-graded types are recorded in the repository baseline file. Accepted range 0 to 1,000. |
| Advanced | **Composition roots** | Program, App, *Startup, *Module, *Factory | Type-name patterns, separated by commas, with * as a wildcard. A type whose name matches is not graded for building its collaborators, which is its job. Clearing the box keeps the saved list. |
| Advanced | **Nesting depth** | 4 | The nesting depth at which a changed method is reported as a design smell. Accepted range 1 to 50. |
| Advanced | **Boolean parameters** | 2 | The number of true/false parameters at which a changed method is reported as flag-driven. Accepted range 1 to 50. |
| Advanced | **Compare changed calls with their siblings** | Off | Reports a changed call to a shared helper that differs from the helper's other call sites. Off by default because the comparison can report differences that are not real on some repositories. |
| Advanced | **Sibling call sites** | 2 | How many other call sites a helper needs before a differing call is reported. Accepted range 1 to 100,000. |
| Advanced | **Sibling files read** | 200 | The most files read from a changed file's folder by the sibling and superseded checks, in name order. Accepted range 1 to 100,000. |
| Advanced | **Superseded name stem characters** | 4 | The shortest shared name stem that marks one type as replacing another in the same namespace. A shorter stem matches more pairs, including unrelated ones. Accepted range 1 to 200. |
| Audit and Reporting | *Coding Style Rules status* | — | Read-only line showing whether the Coding Style Rules from **Settings → DevOps** are prepared for the open repository. |
| Audit and Reporting | **Prepare Again** | — | Prepares the Coding Style Rules again for the open repository. Available while a repository is open and Coding Style Rules are set. |
| — | **Reset Trust Engine to Defaults** | — | Resets every control above; saved at once. |

Settings saved by another running Codayak instance are merged into this window live, with the status line **Settings updated by another Codayak instance** — so two instances sharing one settings file see each other's cap changes without a restart.

### Team Mode
**This Codayak** (your persona: the avatar, **Name**, **Set**, **⟳** — see [Personas](#personas)), **Network → Listening port** (default 41833, range 1024–65535; the leader card on the Team Mode page has a **Port** field that edits this same value) and **Network → Let Codayaks on this network find me** (on by default; Codayak announces only while you lead a session; untick it to stay hidden) and, under **Advanced**, **Specialist final report minimum characters** (default 400, range 0–100,000; the shortest final round a specialist sends without its earlier notes). (The per-run **Revision rounds** limit, 0 to 5 with a default of 1, is the drop-down on the leader's session strip on the Team Mode page.) See [Team Mode](#team-mode).

### Hot Keys
Customise every keyboard shortcut. Defaults below.

---

## Keyboard shortcuts

| Action | Default | Scope |
|---|---|---|
| Send message | Ctrl+Enter | Main window |
| New line in message box | Enter | Message box |
| Cancel streaming response | Escape | Main window |
| Reset session | Ctrl+Shift+N | Main window |
| Switch between dark and light theme | Ctrl+Shift+D | Main window |
| Save conversation | Ctrl+S | Main window |
| Print conversation | Ctrl+P | Main window |
| Go to the message box | Ctrl+L | Main window |
| Diff: next change | F8 | Diff window |
| Diff: previous change | Shift+F8 | Diff window |
| Open bookmarks | Ctrl+Shift+B | Main window |
| Next bookmark | Ctrl+Alt+Down | Main window |
| Previous bookmark | Ctrl+Alt+Up | Main window |
| Chat Nav: next | Alt+Down | Main window |
| Chat Nav: previous | Alt+Up | Main window |

All configurable in **Settings → Hot Keys**, and your choices persist across restarts. The **New line in message box** shortcut is what lets you keep a multi-line composing key after reassigning *Send message* to a bare Enter. The two diff shortcuts only fire when the diff window has focus. The chat view also has **Ctrl+F**, **Ctrl++**, **Ctrl+-** and **Ctrl+0**, described under *Browser conveniences in the chat view*; they are not configurable.

---

## Versioning

Codayak versions read `Major.Minor.Build` — for example `1.8.0`. **Major** changes for a breaking change, **Minor** for a feature release, and **Build** for fixes in between. The version you are running is shown bottom-right of the main window (for example `Build v1.8.0 (13 November 2026)`) — quote it when reporting an issue.

### Update check

Codayak contacts Techniche Labs' update service on startup, then at least once every 24 hours while it stays running, to check for updates (the same request counts this install as active — see the EULA, §6). The request carries exactly two values: a random install identifier created the first time Codayak checks for updates, and the version number. Nothing else is ever sent, and the check fails silently when offline.

### Installing an update

When a newer version is available, a small **Update available** window appears (it is not modal — you can keep working): *"Codayak {version} is available. Install it over the top — your settings and memories are kept."* with three buttons:

- **Update Now** — Codayak downloads the signed installer to `%LOCALAPPDATA%\Coda\updates`, showing progress in the status bar, then checks its **Authenticode signature**: the file must be validly signed and the publisher must be **TECHNICHE LABS PTY. LTD.** Only then does it ask, in a dialog titled *Install Update*, *"Codayak {version} is ready to install. Codayak will close while it installs."* — **Install** launches the installer and closes Codayak; **Cancel** keeps the verified file and offers it again next launch. Neither button is the default. A download that fails verification is deleted and you are told to download it from the releases page instead.
- **Later** — dismisses the notice (closing the window counts as Later); the same version is not offered again for 24 hours.
- **Release Notes** — opens the releases page; the window stays open so you can still choose.

Installing is always your choice; nothing downloads until you click **Update Now**.

**After an update.** If Codayak was running when an installer (or `winget upgrade`) closed it, Windows relaunches it afterwards — Codayak registers with the Windows Restart Manager for this — and the status bar reads *Codayak was restarted after an update — use Restore Session to continue*. The previous conversation is not reopened automatically; click **🕘 Restore Session** to carry on. In the **Microsoft Store edition** the notice is suppressed altogether — the Store manages updates.

---

## Running Codayak without the window

`codayak` is Codayak's command-line interface (CLI), a program that sits in the Codayak install folder beside the Codayak window. It runs headless — one command, no window — and exits with a code a continuous integration (CI) build job or a script can act on. It opens no window, takes no part in the single running copy of Codayak and can run while the window is open.

There are three commands: **verify**, **ask** and **run**. **verify** runs the Trust Engine on a repository and prints the trust report, the same report the window shows. **ask** answers one question about a repository (see [Asking a question](#asking-a-question-without-the-window)). **run** carries out one task on a repository without anyone at the keyboard, an unattended run (see [Giving Codayak a task](#giving-codayak-a-task-without-the-window)).

```
codayak verify --repo C:\work\app --fail-under partly --key-env anthropic=ANTHROPIC_API_KEY
```

### What verify checks

- **The files.** With `--base <branch, tag or commit>`, the files that differ from it. Without it, the working-tree changes against HEAD. A folder that is not a git work tree, or a repository with no commit or no change, is checked as a whole. The output ends with a line that says which of these was used.
- **The checks.** The build, the tests, the security scan, the code style, the specification check when you give a specification, the dependency audit and the flexibility grade, at the depth you choose. Checks that open the application or its interface, and the checks that use your Codayak memory, are reported as not assessed, because they need a person's computer.
- **The model.** Checks that need a model use the provider and model from your settings, or the ones you name. The specification check and the balanced and deep depths need an API key; without one the program stops before it starts and says so.

### Options

| Option | What it does |
|---|---|
| `--repo <folder>` | The repository to check. Required. |
| `--spec <file>` or `--spec-text <text>` | The specification to check the change against. |
| `--depth light`, `balanced` or `deep` | How thorough the run is. Default: the depth in your settings. |
| `--base <git ref>` | Check the files that differ from this branch, tag or commit. |
| `--json` | Print one JSON object instead of the report: version, repository, scope, depth, band, score, headline, findings, checks that were not assessed, every check with its status, time and model, tokens used and time taken. |
| `--report <file>` | Also write the report as an HTML page at this path. Nothing is written unless you give a path. |
| `--fail-under verified`, `partly` or `none` | The lowest result that exits 0. Default: verified. |
| `--time-limit <seconds>` | The most time the run may take. Default: no time limit. |
| `--settings <file>` | The settings file to read. Default: your own settings file. |
| `--provider <name>`, `--model <id>` | The provider and model for checks that need a model. Default: the ones in your settings. |
| `--key-env <provider>=<variable>` | Take that provider's API key from an environment variable. Repeat for more providers. |
| `--verbose` | Also print progress messages on the error stream. |

`codayak --help`, `codayak verify --help` and `codayak --version` show the help and the version.

### Exit codes

| Code | Meaning |
|---|---|
| 0 | The result is at or above the level given with `--fail-under`. |
| 1 | The result is below that level. |
| 2 | The arguments or the settings are not valid: an unknown option, a folder or file that is not there, a missing settings file, or no API key for a check that needs a model. |
| 3 | The time limit or the token budget was reached before a result. The run ends with what it has and the report says so. |
| 4 | The run failed. The log file has the details. |
| 130 | You cancelled the run with Ctrl+C. |

The result stream carries the report or the JSON and nothing else. Messages and errors go to the error stream, so `codayak verify --repo . --json > result.json` always holds one JSON object.

### API keys

A key is read from the environment variable you name with `--key-env`, for example `--key-env openai=OPENAI_API_KEY`, and is used for that run only. It is never taken from the command line, never written to your settings and never written to the log.

### What it never touches

- Your settings file is read and never created, changed or saved. If it is not there, the program stops with exit code 2 and creates nothing.
- Your model list, memory, scheduled tasks and the other files Codayak keeps for the window are not written.
- Codayak writes nothing into the repository. Building and testing the repository still use the repository's own output folders, as they do when you run them yourself.
- The program has its own log file, `cli.log`, in the Codayak logs folder; the window's log is left alone.
- It sends no update check and no usage information. The only thing that leaves your computer is the repository text that a check using a model sends to your provider.

### Asking a question without the window

`codayak ask` puts one question to a model that can only read the repository, and prints the answer.

```
codayak ask --repo C:\work\app --prompt "Where is the retry logic for failed payments?" --key-env anthropic=ANTHROPIC_API_KEY
```

- **What the model can do.** Search and read the source files, list folders, look up the members of a type, search and read documents, and read the git state, differences, history and branches. It cannot change a file, build, run anything, use the internet, a browser, a database or an MCP server.
- **The question.** Give it with `--prompt <text>` or `--prompt-file <file>`. When you give neither and the input is piped in, the question is read from the input.
- **The repository map.** The model starts from the same map of the repository the window uses, at the level of detail the context window allows.

| Option | What it does |
|---|---|
| `--repo <folder>` | The repository to ask about. Required. |
| `--prompt <text>` or `--prompt-file <file>` | The question. |
| `--provider <name>`, `--model <id>` | The provider and model. Default: the ones in your settings. |
| `--key-env <provider>=<variable>` | Take that provider's API key from an environment variable. Repeat for more providers. |
| `--max-rounds <n>` | The most tool rounds. Default: the worker round limit in your settings. |
| `--time-limit <seconds>` | The most time the run may take. Default: 600. |
| `--json` | Print one JSON object instead of the answer: version, repository, model, answer, rounds, the tool calls with their time and outcome, tokens, time taken, whether it is incomplete and why. |
| `--transcript <file>` | Also write the question, the tool calls and the answer as a Markdown file. The file must be outside the repository. |
| `--settings <file>`, `--verbose` | As for verify. |

Exit codes: 0 the question was answered; 2 the arguments or settings are not valid (including no API key, no repository or no question); 3 a limit was reached (rounds, time or the context window), the answer so far is printed and marked incomplete; 4 the run failed; 130 you cancelled the run with Ctrl+C. The answer is on the result stream and nothing else is; messages and errors go to the error stream.

Ask never writes into the repository or into your settings and stores.

### Giving Codayak a task without the window

`codayak run` gives Codayak one task on a repository and lets it work with nobody at the keyboard. It uses the window's tools; with `--write` it also applies the same coding-style and pull-request rules as the window. It ends with a report of what it did.

```
codayak run --repo C:\work\app --prompt "Add a null check to PaymentService.Charge" --write --verify --key-env anthropic=ANTHROPIC_API_KEY
```

**Safety rules**

- **Read-only unless you say otherwise.** Without `--write` the run has the same tools as **ask**. With `--write` it can change files for this run only; your Write to Repo setting and your settings file are never changed.
- **Tool groups.** The run has only the groups below. `--allow` adds groups by name, separated by commas or repeated; a name that is not a group is an error that lists the valid names.
- **Never available.** Browser and desktop testing, MCP servers, speech, image and video generation, Team Mode, worker offload, the research panel, scheduled tasks, skills and writes to learning memory. Lessons and skills are not available in an unattended run.
- **Nothing waits for an answer.** A question that needs a person is answered no: a new website for the browser, a database that is not registered as a test database marked to run without asking, or going on after the token budget.
- **Backups and the list of changes.** Every file the run replaces or removes is copied to `.coda/backups` in the repository first. Besides the changed files and that folder, a writing run adds `.coda/` and `.codaignore` to the repository's local Git exclude file (`.git/info/exclude`). The run ends by listing each file it changed, whether it was added, modified or deleted, and its backup. Nothing is rolled back automatically: to undo a change, copy the listed backup over the file.
- **Paths stay inside the repository.** A path outside the repository folder is refused.
- **One writing run at a time.** A second `run --write` on the same repository is refused with exit code 2. A Codayak window that has the same repository open is not detected, so do not use both on one repository at the same time.
- **Keys.** Keys come only from environment variables named with `--key-env`. They are never written to the log, the transcript or the JSON.

| Tool group | What it lets the run do | Without naming it |
|---|---|---|
| `read` | Read and search source files, documents and type details | On |
| `git-read` | Read git status, differences, history and branches | On |
| `patch` | Edit existing files and create new files, folders and test projects | With `--write` |
| `file-ops` | Delete, move and copy files and folders, and list or restore backups | With `--write` |
| `build-test` | Build the project and run its tests | With `--write` |
| `git-write` | Commit files and create or switch branches | Only when named |
| `run-project` | Start, read and stop the project's application | Only when named |
| `dotnet-cli` | Run dotnet commands, for example adding a package | Only when named |
| `database` | Run SQL on a registered test database marked to run without asking | Only when named |
| `web-search` | Search the internet | Only when named |

Groups that change the repository need `--write`.

| Option | What it does |
|---|---|
| `--repo <folder>` | The repository to work on. Required. |
| `--prompt <text>` or `--prompt-file <file>` | The task. When you give neither and the input is piped in, the task is read from the input. |
| `--write` | Let the run change files. |
| `--allow <group>[,<group>...]` | Add tool groups. |
| `--verify` | When the run has finished, check the files it changed with the Trust Engine and print the trust report. The settings **Fix and verify again automatically**, **Rounds** and **Fix down to** decide whether the findings go back to the model for another round. Without `--verify` no check runs. |
| `--fail-under verified`, `partly` or `none`, `--spec <file>` | With `--verify`: the lowest result that exits 0, and the specification to check the change against. |
| `--max-rounds <n>` | The most tool rounds. Default: **Max tool-call rounds** in your settings. |
| `--time-limit <seconds>` | The most time the run may take. Default: 1800. |
| `--json` | Print one JSON object: version, repository, model, answer, rounds, tool calls, the files changed with their backups, the verification (the same object as `verify --json`, or null), tokens, time taken, whether the run is incomplete and why. |
| `--transcript <file>` | Also write the task, the tool calls, the files changed and the final report as a Markdown file outside the repository. |
| `--provider <name>`, `--model <id>`, `--key-env <provider>=<variable>`, `--settings <file>`, `--verbose` | As for **ask**. |

Exit codes: 0 the task was done, and with `--verify` the result is at or above `--fail-under`; 1 with `--verify`, the result is below `--fail-under`; 2 the arguments or the settings are not valid, or another run is already writing to the repository; 3 a limit was reached (rounds, time, the context window or the token budget), and the changes made so far are kept and listed; 4 the run failed; 130 you cancelled the run with Ctrl+C, and the changes made so far are kept and listed.

**In a build job**

```
# verify: fail the build when the change is not at least partly verified
codayak verify --repo . --base origin/main --fail-under partly --key-env anthropic=ANTHROPIC_API_KEY

# run: let Codayak make a change, check it, and keep the result
codayak run --repo . --prompt-file task.md --write --verify --fail-under partly --json --key-env anthropic=ANTHROPIC_API_KEY > result.json
```

### What is not available

There is no chat in the program. **ask** can only read, and **run** can only change files when you give `--write`. A question that would need an answer from a person, such as whether to go on after the token budget is reached, is answered no.

## Troubleshooting

### "No provider is set up"
**Settings → LLM Providers**, paste a key.

### Context-window exceeded errors
- **Reset Session** → keep last N exchanges, drop the rest.
- Lower the source-code-map threshold (forces skeleton mode sooner).
- Detach large reference files.
- If the chat shows `[Context budget exceeded — … Not sent. …]`, Codayak refused the round on purpose rather than send a request that would not fit: lower **Max tokens**, raise the model's context window (for a local endpoint, its **Context window tokens**), Reset, or narrow the task. See [Context protection and result limits](#context-protection-and-result-limits).

### Memory count never seems to grow
Open Codayak's own log, `app.log` (see [Log file location](#log-file-location)), and filter on `[funnel]` — every create, skip and inject decision is logged there with its reason (confidence floor, budget, duplicate merged, threshold not yet reached).

### Memory search shows nothing

- Confirm **Settings → Memory → Enable Learning Memory** is ticked.
- Confirm the embedding model is downloaded (banner above the grid).
- Lower **Proactive min score** temporarily to confirm the pipeline is wired up.

### "No web search provider is set up"
**Settings → Web Search**: pick a **Search provider** and, for Serper / Tavily / SerpAPI / Brave / Microsoft Web IQ, paste its key (the **Get an API key** link opens the right page). **LLM Provider** needs no search key, but the LLM provider it resolves to must have a key *and* offer server-side search — the longer variant of the message says which condition failed. *"Image search is not available through the LLM Provider"* means exactly that: choose Serper, Tavily, SerpAPI, Brave or Microsoft Web IQ for image searches.

### "Update could not be verified"
The downloaded installer failed its signature check (unsigned, wrong publisher, broken trust chain, or not an executable) and was deleted. Download the installer from the releases page instead; the file there is signed by TECHNICHE LABS PTY. LTD.

### First launch after an install is slow
The first start of a freshly installed or upgraded build pays a one-off cost outside Codayak's control (the .NET runtime compiling new binaries and Windows scanning them). A splash screen shows immediately so you can see it is alive; later launches are fast.

### Tool calls fail with "no repo loaded"
Repo-required tools need **Select Repo** first. Write-bearing tools additionally need **Write to Repo** ticked.

### Embedding model download fails
The default URL points at HuggingFace. If HF moves the file, Codayak's web-search URL resolver tries to find the new one automatically — watch the status bar. The resolved URL is persisted, so it only happens once.

### Speech doesn't work
- Check the API key for the selected provider (**Settings → Audio Models**). LLM-provider speech models use the key from **Settings → LLM Providers**; the dedicated providers (Deepgram, ElevenLabs, AssemblyAI, Azure) have their own key fields on the Audio Models tab.
- Confirm the provider drop-down matches the credentials entered.
- Click **Test Voice** in the provider's section: it reports the exact problem — for example `Deepgram rejected the key (HTTP 401) — check it at console.deepgram.com.` — without sending a chat. If a reply could not be read aloud, the reply still appears as text and a muted line beneath it says `Speech failed: …`.
- For Conversation Mode, both TTS and STT must be enabled.

### A self-hosted model stops before it answers

1. Open the server in **Settings → LLM Providers → Self-Hosted LLMs** and select **Edit**.
2. Raise **Reply time limit minutes**. It is 10 by default and accepts 1 to 240. A large model on a computer without a graphics card can need much longer for a long prompt.
3. If the model is slow from the first message, lower **Compact prompt window percent** on **Settings → Code Map → Self-Hosted Models**, so the conversation switches to the shorter prompt sooner.

### Text read from a scan has wrong digits

Raise **Scan reading resolution dpi** under **Settings → Tools → Advanced**. It is 300 by default and accepts 150 to 600. A higher value reads small print more reliably and takes longer.

### Log file location
- Codayak's own log: `%LOCALAPPDATA%\Coda\logs\app.log`. Always available, rotated each session; archives older than the retention window are swept on startup.
- Your own application's debug log (the convention Codayak follows for the apps it builds): `{repo}/.coda/Logs/debug.log` — written by your app at runtime under `.coda/`, so one ignore entry covers it. Codayak reads it first when you report a bug in your app.
- For more detail while reproducing a problem, tick **Settings → General → Diagnostics → Enable verbose debug logging**.

---

## Where things live on disk

| Location | Contents |
|---|---|
| `%LOCALAPPDATA%/Coda/coda-settings.json` | All settings |
| `%LOCALAPPDATA%/Coda/models.json` | Model catalogue (seeded on first launch, then kept up to date by Fetch Latest) |
| `%APPDATA%/Coda/wiki-cache/` | Cached wiki page trees (one JSON per wiki) |
| `%APPDATA%/Coda/team-mode.key` | Team Mode Ed25519 identity keypair |
| `%APPDATA%/Coda/team-mode.avatar.{name}.png` | Team Mode picture, saved under the name it belongs to |
| `%APPDATA%/Coda/Sessions/` | Team Mode session state |
| `%LOCALAPPDATA%/Coda/Embeddings/` | BGE ONNX model + vocab |
| `%LOCALAPPDATA%/Coda/learning.db` | SQLite memory store |
| `%LOCALAPPDATA%/Coda/updates/` | Installers downloaded by **Update Now**, kept until installed |
| `MyDocuments/Codayak/tasks.json` | Scheduled wake-ups — one file for your Windows profile, whichever repository is open |
| Saved conversations (`coda-conversation-….md`) | The conversation, its session task list and its bookmarks (both stored in a hidden block in the Markdown), and the session's name |
| `{repo}/.coda/backups/{timestamp}/` | Per-write file backups |
| `{repo}/.coda/map-cache/` | Cached source-code map for the repository (rebuilt automatically when files change) |
| `{repo}/.coda/verification/` | Trust Engine reports |
| `{repo}/.coda/verification/findings.json` | The findings ledger: what you accepted or put off, shared by every Codayak on the repository |
| `{repo}/.coda/metrics/flexibility.json` | The repository's flexibility grade, saved by **Grade Flexibility** |
| `{repo}/.coda/task_manifest.json` | Coordinator project manifest (cumulative across phases) |
| `{repo}/.coda/Logs/debug.log` | Your application's debug log — written at runtime by the app Codayak builds for you, following Codayak's logging convention (Codayak itself does not write it) |
| `%LOCALAPPDATA%\Coda\logs\app.log` | Codayak's own application log |
| `{repo}/Documents/` | Codayak-generated artefacts in repo-write mode |
| `MyDocuments/Codayak/Documents/session_{timestamp}/` | Codayak-generated artefacts in scratch mode |

---

## Glossary

The terms this guide uses, in one spelling each.

| Term | Meaning |
|---|---|
| authenticated encryption | Encryption that also detects any change to the data. Team Mode messages use it. |
| Authenticode | The Windows format for signing programs. The installer and the application are signed and timestamped by TECHNICHE LABS PTY. LTD. |
| back-off | Waiting before trying again, and running fewer tasks at once, after a provider reports it is overloaded. |
| barge-in | Interrupting a spoken reply by talking. |
| blast radius | Everything a change can affect: the dependent files, the projects to build and the tests to run, found by change impact analysis. |
| browser automation | Driving a real browser by program: open, read, click and type. |
| cache breakpoint | A marker that tells the provider where a cached block ends. |
| cache hit rate | The share of input tokens the provider served from its cache. |
| cache keep-alive | A silent one-token request that renews a cache before it lapses. |
| cache lifetime (TTL) | How long the provider keeps a cached block unless it is read again: 5 minutes or 1 hour. |
| cache routing key | A short code made from the conversation, with none of its text in it, that sends a conversation back to the server holding its prompt cache. |
| changed-line coverage | Test coverage measured only on the lines you changed. |
| command-line interface (CLI) | A program you run by typing a command. `codayak` is Codayak's. |
| context checkpoint | A one-round pause in which the model writes a note to itself, after which the same task continues. |
| context compaction | Folding old exchanges into a short record, written by rule with no extra model call. |
| context meter | The figure in the top toolbar that shows how full the model's context window is. |
| context window | The most tokens a model can take in one request. |
| continuous integration (CI) | A build job that runs automatically, for example when code is pushed. |
| dependency graph | Which types inherit from, are injected into or call which others. |
| dependency vulnerability audit | A check of your packages, transitive ones included, against known vulnerabilities. |
| diarisation | Labelling which speaker said each utterance. |
| embedding | A list of numbers that stands for the meaning of a piece of text. |
| failover | Passing a failed task to the next capable model. |
| function calling (tool use) | A provider feature in which the model returns the name and arguments of a tool instead of text. |
| headless | Running with no window. |
| hybrid search | Search that combines similarity of meaning with keyword matching in one ranking. |
| inpainting | Repainting only a marked region of an image. |
| input token budget | The part of the context window a request may use: the window less the output reservation. |
| LLM-as-judge | A model that rules on a question against given evidence. |
| Model Context Protocol (MCP) | A standard by which a program or web service offers tools to an application. Codayak is an MCP client and uses tools only. |
| model routing | Choosing which worker runs a task, by policy and need. |
| optical character recognition (OCR) | Reading the text in a picture. |
| paused tool | A tool that Codayak has stopped calling for a while after repeated failures. The pause is per tool. |
| peer-to-peer | Instances talk directly, with no server between them. |
| prompt caching | Having the provider keep the repeated start of a request and bill it at a lower rate. |
| quality gate | A check that must pass; one failure makes the result NOT VERIFIED. |
| result digesting | Replacing a large tool result with a short summary written by a worker when it arrives; the original stays retrievable by its handle. |
| retrieval-augmented prompting | Adding retrieved text to a request before the model answers. Learning Memory does this with Codayak's own lessons. |
| self-correction | Fixing what verification found, then verifying again, within a set number of rounds. |
| self-hosted LLM | A model you run yourself, on your computer, your network or behind your own gateway. |
| source-code map | A syntax-tree index of your C# projects, types and members with their dependencies. |
| static security scan | A scan of code for insecure patterns without running it. Codayak's is pattern-based. |
| streaming speech-to-text | Speech sent to the provider as you talk, with partial results shown as they arrive. |
| tool search (deferred tool loading) | A provider feature that finds a tool by name and description when it is needed, so the tool is not sent with every request. |
| tool-calling loop | The cycle in which the model asks for a tool, Codayak runs it and returns the result, until the task is done. |
| tool-result elision | Replacing a tool result the model has already used with a short stub. |
| UI Automation | The Windows accessibility interface that lets a program read and operate another program's controls. |
| worker | A lower-cost model that runs background tasks. |
| working set | A ranked set of files chosen for a job, each with the reason. |
| Write to Repo | The switch that allows Codayak to change files. |

---

*End of guide. Suggestions and corrections welcome via GitHub issues.*

