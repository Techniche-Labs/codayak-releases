<h1 align="center">Codayak</h1>

<p align="center"><strong>The AI coding workbench that writes your code, builds it, tests it — and proves it works before you release it.</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows-0078d4" alt="Platform: Windows">
  <img src="https://img.shields.io/badge/.NET-8-512bd4" alt="Built on .NET 8">
  <img src="https://img.shields.io/badge/licence-free%20for%20personal%20%26%20commercial%20use-2ea44f" alt="Licence: free for personal and commercial use">
<img src="https://img.shields.io/badge/version-1.8.1-informational" alt="Version 1.8.1">
</p>

<p align="center">
  <a href="https://apps.microsoft.com/detail/9MZRQ7T6ZVHL"><img src="https://img.shields.io/badge/Microsoft%20Store-get%20Codayak-0078d4?style=for-the-badge&logo=microsoft" alt="Get Codayak from the Microsoft Store"></a>
  <a href="https://github.com/Techniche-Labs/codayak-releases/releases/latest"><img src="https://img.shields.io/badge/⬇%20download-latest%20release-2ea44f?style=for-the-badge" alt="Download the latest release"></a>
</p>

**Codayak** — **C**ode **O**rchestration & **D**evelopment **A**ssistant: **Y**our **A**utomation **K**it — is built for .NET and Visual Studio teams. It is a desktop application, not an editor plug-in or a cloud service.

Codayak is a free Windows AI coding workbench that reads your repo, writes and builds code, runs your tests and SQL, and verifies its own work — on your own API keys across eight LLM providers. There is no subscription. Codayak also works with models you host yourself — Ollama, LM Studio, vLLM and other local servers — and the results depend on how well the model handles tool calling.

Point Codayak at a .NET repository and describe the change in plain language. It indexes your C# code with Roslyn into a source-code map and dependency graph, then runs a tool-calling loop on each provider's native function calling: it edits files, builds with MSBuild and runs your tests on your machine. It verifies the result across seven aims through quality gates — build, tests with changed-line coverage, a pattern-based static security scan mapped to OWASP and CWE, a dependency vulnerability audit and an LLM-judged spec check — and shows you the evidence as a trust band and a 0–100 quality score. It reviews pull requests on Azure DevOps and GitHub, uses browser automation of a real Chrome session and Microsoft UI Automation to test the UI it changed, runs SQL on five database engines behind a consent gate, and keeps token use down with prompt caching, context management and workers — lower-cost models that run background tasks. Use Anthropic, OpenAI, xAI, Google, Microsoft Foundry, MiniMax, Moonshot or Zhipu, or a self-hosted model through Ollama, LM Studio, vLLM or llama.cpp. A command-line interface (CLI) runs Codayak headless in a CI job, and a Model Context Protocol (MCP) client adds the tools of MCP servers. Every file it changes is backed up first and shown in a side-by-side diff. It is proprietary freeware for Windows 10 and 11.

<p align="center">
  <img src="docs/images/coda-devbot.png" alt="The Codayak devbot" width="180">
</p>

## Download and install

**Easiest: [get Codayak from the Microsoft Store](https://apps.microsoft.com/detail/9MZRQ7T6ZVHL).** It is the same signed build; the Store handles installation and updates (the in-app update notice is not shown in that edition), Windows raises no SmartScreen prompt, and it shares the same settings and memory files as the installer below, so you can switch between the two.

**Or use the signed installer:**

1. **[Download the latest release](https://github.com/Techniche-Labs/codayak-releases/releases/latest)** — grab `Codayak_Setup_x.y.z.exe` from the Assets list and run it. The installer and application are Authenticode-signed, timestamped, by **TECHNICHE LABS PTY. LTD.**
2. **Requirements** — 64-bit Windows 10 (1809) or later / Windows 11. The .NET runtime (from 1.7.0) and the Microsoft Visual C++ runtime (from 1.8.1) are included, so there is nothing extra to install; the installer only checks for the Microsoft Edge WebView2 Runtime (already present on Windows 11) and directs you to it if missing.
3. **Connect a provider** — Codayak needs an API key for at least one supported LLM provider (Anthropic, OpenAI, xAI, Google, MiniMax, Moonshot, Zhipu or Microsoft), or a local model server such as Ollama, which needs no key.
4. **Choose who it's for.** The installer asks whether to install for all users (needs administrator rights) or **for me only** (no elevation needed).
5. **Windows SmartScreen may warn on first run of a new release because it's new** — click **More info**, confirm the publisher is **TECHNICHE LABS PTY. LTD.**, then click **Run anyway**.
6. **Upgrading?** Just run the new installer over the top — settings, sessions and memories are preserved. From 1.7.0 Codayak offers this itself: when a newer version exists an **Update available** notice appears with **Update Now / Later / Release Notes**; Update Now downloads the installer, verifies its signature (publisher TECHNICHE LABS PTY. LTD.) and only then offers to install. (1.6.0 has no updater, so this first upgrade is a manual download; later ones are offered in-app.)

---

**Contents** — [What it can do](#what-it-can-do) · [How a request flows](#how-a-request-flows) · [Why it's different](#why-its-different) · [Getting started](#getting-started) · [Feature reference](#feature-reference) · [Safety and privacy](#safety-and-privacy) · [Licence](#licence)

**Feature deep dives** — [The Trust Engine](#the-trust-engine) · [Whole-repo intelligence](#whole-repo-intelligence) · [Existing code and documents](#working-with-your-existing-code-and-documents) · [The multi-file Coordinator](#the-multi-file-coordinator) · [The research panel](#the-research-panel) · [The tool suite](#the-tool-suite) · [Diffs and rollback](#see-and-reverse-every-change) · [Learning Memory](#learning-memory) · [Team Mode](#team-mode) · [Web search](#web-search) · [Image generation](#image-generation) · [Video generation and analysis](#video-generation-and-analysis) · [Speech and Conversation Mode](#speech-and-conversation-mode) · [Meeting Assistant](#meeting-assistant) · [Everything else, including tasks, bookmarks and Operations](#everything-else)

---

<p align="center">
<img src="docs/images/coda-hero.png" alt="Codayak — an AI coding workbench for Windows" width="900">
</p>

---

## What it can do

| | |
|---|---|
| 🧠 **Reads your whole repo** | A full source-code map — a Roslyn syntax-tree index of your C# projects, types and members with a dependency graph — plus dependency-aware retrieval that pulls coherent slices for cross-cutting work. |
| ✍️ **Writes and patches code** | Surgical find/replace, line-range and between-marker edits. Every write is backed up first and shown in a side-by-side diff. |
| 🔨 **Compiles and tests it** | Build, run tests, run the app, scaffold test projects, drive the `dotnet` CLI — so it fixes what it broke instead of handing you a guess. |
| 🏗️ **Builds whole features** | Ask for something that needs six or more new files and the assistant plans a file manifest that the Coordinator builds across independent worker sessions, dependencies first, retrying what fails and resuming an interrupted build. |
| 🗄️ **Runs real SQL** | Executes real SQL against SQL Server, PostgreSQL, MySQL/MariaDB, SQLite or Oracle through bundled database drivers, behind a consent gate and a read-only guard for test databases marked read-only, to query, inspect and test the database code it just wrote. |
| 🌐 **Drives a real browser** | Browser automation of a real Chrome session: it snapshots the page's elements, then clicks and types through the flow to verify the UI it changed. |
| 🖥️ **Drives Windows apps** | Attaches to a desktop app through Microsoft UI Automation, reading its control tree, clicking and typing, and exercises the controls it just built. |
| 🔍 **Reviews pull requests** | Line-by-line review on Azure DevOps and GitHub under *your team's* rules — comment-only unless you explicitly ask it to vote. |
| ✅ **Verifies its own work** | The Trust Engine is a verification pipeline: it builds, tests, style-checks, security-scans, smoke-launches and spec-checks the change across seven aims, applies hard quality gates, then reports a trust band and a 0–100 score with `file:line` evidence — and says plainly what it could not assess. |
| 🛡️ **Guides you through securing your systems** | Tell it about your servers, the websites on them and your network, and it guides you through checking each one: missing security updates and restarts on each server, version leaks, security headers and exposed files on each site, the ports that answer from the internet, firewall rules, logs, vulnerable packages and insecure code. For each finding it shows you how to lock it down. See **[Check your systems for security openings](USER_GUIDE.md#check-your-systems-for-security-openings)**. |
| 🖥️ **Runs in your build job** | The `codayak` command-line interface (CLI) runs Codayak headless, for a CI build job or a script. `codayak verify --repo <folder>` runs the Trust Engine without the window and exits with a code your pipeline can act on; settings are read, never written, and API keys come from environment variables. `codayak ask --repo <folder> --prompt <question>` answers one question about a repository with read-only tools and never changes it. `codayak run --repo <folder> --prompt <task> --write` carries out one task as an unattended run, read-only unless you add `--write`, with its tool groups opt-in: every file it replaces is backed up first, it ends by listing each file it changed, and `--verify` checks those files with the Trust Engine. |
| 📚 **Learns from its failures** | Learning Memory distils durable lessons into a local store and adds the relevant one to a request (retrieval-augmented prompting) before you hit the same wall twice. |
| 🎨 **Makes pictures, video and speech** | Four image providers with reference-image editing, text-to-video and image-to-video, video analysis, and TTS/STT across six speech services. |
| 🧭 **Runs a research panel** | Fans one question across up to 10 worker models in parallel with different analytical framings, then hands every perspective back to be judged. |
| 🧩 **Acts as a Model Context Protocol (MCP) client** | Add an MCP server under **Settings → Tools** and its tools join the tool list. Codayak reaches a program over stdio and a web address over Streamable HTTP, asks before each call and keeps secrets out of your settings. Tools only; there is no browser sign-in flow. |
| 🔌 **Works with the provider you already use** | Eight cloud providers — Anthropic, OpenAI, xAI, Google, Microsoft, MiniMax, Moonshot, Zhipu — plus any number of **self-hosted LLMs** (Ollama, LM Studio, vLLM, llama.cpp or your company's gateway) in five API formats. **Find Servers…** looks for model servers on your computer and, when you allow it, your network, and fills in the connection. Switchable from the toolbar. |

### See it in action

**Watch the 2½-minute demo** — a vague ticket becomes acceptance criteria, the blast radius is mapped, the change is built and tested, the Trust Engine proves it, then browser testing, real SQL and a GitHub pull-request review:

<p align="center">
<a href="https://www.youtube.com/watch?v=ZEAuq8zXmyA"><img src="https://img.youtube.com/vi/ZEAuq8zXmyA/maxresdefault.jpg" alt="Watch the Codayak demo on YouTube" width="900"></a>
</p>

Screenshots taken with Codayak 1.8.0 working on [OrchardCore](https://github.com/OrchardCMS/OrchardCore) (245 projects, 10,420 files).


**From a vague ticket to acceptance criteria, grounded in the code**

<p align="center">
<img src="docs/images/ticket-to-acceptance-criteria.png" alt="Codayak turning a vague ticket into a user story with Given/When/Then acceptance criteria and open questions, grounded in the OrchardCore source" width="900">
</p>

**The blast radius of a change, before anything is touched**

<p align="center">
<img src="docs/images/blast-radius.png" alt="Codayak listing every call site and file affected by changing a method in OrchardCore, and flagging where there is no test coverage" width="900">
</p>

**The change written, built and tested**

<p align="center">
<img src="docs/images/change-and-tests.png" alt="Codayak making a guarded change and a new unit test, building the solution and running the test suite" width="900">
</p>

**Testing the UI in a real browser**

<p align="center">
<img src="docs/images/browser-ui-test.png" alt="Codayak driving a real Chrome session on a product page: its report of the page's links, controls without an accessible name, console and network above, and the live page it tested below" width="900">
</p>

**Eight providers, or a local model**

<p align="center">
<img src="docs/images/llm-providers.png" alt="The Codayak toolbar with the provider dropdown open: Anthropic, OpenAI, xAI, Google, MiniMax, Moonshot, Zhipu and a self-hosted Ollama server — the providers you have set up" width="900">
</p>

<p align="center">
<img src="docs/images/local-model.png" alt="Codayak running qwen3-coder:30b locally through Ollama, calling its tools and answering from the repository" width="900">
</p>

---

## How a request flows

Your message goes to the model you chose; the model calls tools that run **on your machine**; the Trust Engine checks the result; the verdict and the diff come back to you.

<p align="center">
  <img src="docs/images/coda-flow.svg" alt="How a request flows through Codayak — your message goes to Codayak, which calls your chosen LLM provider; the provider calls tools that run locally on your machine; the Trust Engine verifies the result; the answer, diff and report come back to you, and lessons learnt are stored in a local learning memory" width="900">
</p>

---

## Why it's different

**It verifies instead of hoping.** Most assistants generate plausible code and hand it over. Codayak can build it, test it, scan it and spec-check it, then give you a trust band and the evidence behind it.

**It remembers between sessions.** Lessons from what broke *and* what fixed it are stored locally and surfaced on future turns — you explain a convention once, not every session.

**It sees the whole codebase.** A tiered source-code map plus dependency-aware retrieval means it changes a thing consistently everywhere, not just in the file in front of it.

**Nothing changes without a trail.** Auto-backup before every write, a side-by-side diff, and one-command rollback. The **Write to Repo** switch is off until you turn it on.

### How it compares

| Capability | **Codayak** | Cursor | GitHub Copilot | Claude Code | Cline | Windsurf |
|---|---|---|---|---|---|---|
| Verifies its own output (build, tests, security, standards, spec; scored report with evidence) | **Yes** | No ¹ | No | No | No | No ¹ |
| Builds with MSBuild and runs your test suite itself | **Yes** | Yes | Yes | Yes | Yes | Yes |
| Executes SQL against SQL Server, PostgreSQL, MySQL, SQLite, Oracle | **Yes** | No * | No * | No * | No * | No * |
| Drives a real Chrome session to test web UI | **Yes** | No * | No * | No * | Yes | No * |
| Tests a Windows desktop app through UI Automation | **Yes** | No | No | No | No | No |
| Posts line-level pull-request review comments | **Yes** — Azure DevOps and GitHub | Yes (paid) | Yes | Yes | No | Yes |
| Azure DevOps work items and wikis | **Yes** | No | Partial | No * | No * | No |
| Self-hosted models (Ollama, LM Studio, vLLM; five API formats) | **Yes** | No | No | No | Yes | No |
| Price | **Free** | Paid | Paid | Paid | Free (your key) | Paid |

\* Requires a third-party Model Context Protocol server. ¹ Review tools that find bugs in a diff; they do not build, test or spec-check the output. Checked 15 October 2026 — full table with notes and sources on the **[comparison page](https://www.technichelabs.com.au/codayak-compare.aspx)**.

---


## Getting started

Everything you need to set up — adding an LLM key, wiring up web search, and the options worth switching on from day one — lives in the User Guide's **[Get running fast](USER_GUIDE.md#get-running-fast)** walkthrough. On first launch the **Welcome to Codayak** window asks for the two things that matter — an LLM provider key and a web-search provider — with a **Get an API key** link for each, and comes back whenever no LLM key is configured.

Help ships inside the app: the **❓** icon opens the README, the full user guide and the licence at any time.

📘 Full reference: **[USER_GUIDE.md](USER_GUIDE.md)** · 📄 Licence: **[EULA.md](EULA.md)**

---

## Feature reference

### The Trust Engine

<img src="docs/images/trust-engine.png" alt="" align="right" width="130">

Verify before you trust — the layer that runs after generation and before you rely on the result.

<p align="center">
<img src="docs/images/trust-report.png" alt="A Codayak trust report on the OrchardCore repository, scoped to the one file changed: Verified — 0 errors and 0 warnings, 3,249 of 3,375 tests pass with 126 known failing tests accepted as pre-existing, no code style introduced, nothing open in security, and anything it could not check listed as not assessed" width="900">
</p>

- **A real verdict, not a vibe** — a trust band (High / Moderate / Low), a 0–100 quality score, seven aim rows, every finding with `file:line` and the rule or requirement it breaches, and a NOT ASSESSED list for anything it could not examine. A failed quality gate — build, tests, a Critical/High security finding, a vulnerable package, a failed app launch — is **NOT VERIFIED**, never averaged away, and a check that could not run, such as the build or the specification check, is shown as **Partly verified** in amber, never as green.
- **Seven aims** — compiles · tests pass with changed-line coverage (measured on the lines you changed) · code style (`dotnet format`, analyzers and your coding-style rules) · UI style (the app is launched and its window inspected) · security (a pattern-based static scan mapped to OWASP Top 10:2025 and CWE, a `dotnet list package --vulnerable` dependency audit that includes transitive packages, and a model-judged review of sensitive files) · spec compliance (an LLM judge rules on each requirement in a checklist extracted from your spec) · learned lessons respected. Build, tests, Critical or High security findings, vulnerable packages and a failed launch are quality gates: one failure and the change is NOT VERIFIED.
- **Scoped to the change** — it builds and tests the blast radius (found by change impact analysis) of the files changed this session, not the whole repository. A check of code that has not changed since the last completed check shows the earlier result instead of running again, and while a peer or open task-list items mean more work is coming, the automatic check spends no tokens and the checks that need a model wait until that work is done.
- **Smoke scripts** — drop a `.coda/smoke/<feature>.md` script (six plain verbs) and Balanced/Deep verifications drive it against the launched app.
- **You see the spend first** — a check that will use more than **Warn above tokens** (250,000 by default, set in **Settings → Trust Engine**) says so before it runs, and you can cancel it. Light / Balanced / Deep decide what runs, and a check that is due always runs to completion.
- **A report you can read at a glance** — it opens with the score and a one-line verdict, then the seven checks, then a **TO FIX** list grouped Critical, High, Medium and Low. Each item names the file and line, the fix, and **Accept** and **Later** links, so you decide what stays open without a re-run. A test that was already failing is listed as known failing and never fails the gate.
- **Self-review before hand-over** — when **Self-verify** lets the review run (it starts at **Conservative**, which checks larger changes; **User Prompted** never runs it unasked), Codayak verifies its own change before it says a turn is done and fixes what it finds in a bounded self-correction loop, up to the number of **Rounds** you set (3 by default) and down to the severity you choose with **Fix down to** (**High and above** by default). Turn **Fix and verify again automatically** off to get the report only.
- **Tunable eagerness** — from "only when I ask" through to "check almost every change".
- **Audit trail** — every report is written to `.coda/verification/`.

### Whole-repo intelligence

- **Full source-code map** injected into the model's context — a Roslyn syntax-tree index of your C# projects, types and members, with a dependency graph built from inheritance, constructor injection and method-body references.
- **Skeleton fallback** when the map would eat too much of the context window; the model then pulls individual type details on demand (~2 KB per type instead of whole files).
- **Working sets** — dependency-aware retrieval: similarity to your description picks the starting files, a walk of the dependency graph adds what they depend on, and each file comes back with the reason it was included.
- **Respects your ignore rules and remembers the map** — `.codaignore` and, in a git repository, `.gitignore` are honoured, and the map is cached between runs so a repository you reopen is ready at once. The map is checked against the repository before every request, so a file another Codayak, your editor or git changed is already known.

### Working with your existing code and documents

**Attachments — drop anything in.**

- **Drag and drop** files straight onto the message box, or use the attach buttons for **files** or a whole **directory** (recursively scanned for readable files up to 10 MB each, skipping build and dependency folders and binary files).
- **Paste an image from the clipboard** — a screenshot or copied picture is saved as a PNG and attached. Pasting files you copied in Explorer attaches them too; ordinary text paste is unaffected.
- **It reads the formats you actually have** — attachments go through a conversion pipeline that extracts text on your computer from PDF, Word, Excel, PowerPoint, OpenDocument, Rich Text, web page, email and notebook files, and lists archives. For a model that cannot see pictures, Codayak reads the text of a picture or scanned page with optical character recognition (OCR) on your computer (English is installed and other languages can be added) and marks it as text read from a picture, which may contain errors.
- **Office Documents — Word, Excel and PDF, end to end** — ask for a formatted spreadsheet and Codayak writes a real `.xlsx`: bold header row, typed numbers and dates, live formulas such as `=SUM(B2:B9)`, fills, fonts, borders and alignment on any cell or column, conditional formatting (for example a red fill on negatives), merged cells, currency and percent formats, column widths, frozen panes, filters and totals, from a JSON or Markdown description — or into an `.xlsx`/`.xltx` template you supply. `EditExcelDocument` then changes an existing workbook: set cells and formulas, append rows, add, rename or delete sheets, set column widths, add conditional formatting, merge cells, clear ranges and set the title — the original is never replaced unless you say so. For Word, attach several `.docx` files and ask Codayak to summarise, revise or merge them, then have it write the result out as a new `.docx`. Supply a `.dotx`/`.docx` template and the output inherits its styles, headers and footers, and page setup. Attachment reading is text-only, so the sources' own tables and images don't carry across — the template supplies the look.
- **PDFs, read and written** — a scanned PDF with no text layer is shown to a vision model page by page, from an attachment or on request with `ReadImage` (`pages` such as `3` or `1-4`), so the page images are what the model reads; and Codayak writes PDFs from Markdown (`CreatePdfDocument`: headings, lists, tables, images, header and footer text, A4 or Letter) and edits existing ones (`EditPdfDocument`: merge, split, extract, delete, reorder and rotate pages, append pages, stamp text or an image, set the title and author — originals are never replaced unless you say so). It also changes existing Word documents in place (`EditWordDocument`: replace text, replace or delete a section, insert content, write table cells — the layout, styles, table of contents, headers and footers are kept), and every tool that writes a file leaves an existing one alone unless you agree, backing it up first.
- Attachments show as a chip on your message and stay in the transcript afterwards.

**Reference repositories, directories and wikis** — read-only context you attach in the system-prompt area:

| What you attach | What it gives the model |
|---|---|
| **Reference repository** | Another repo's source-code map — always skeleton form — as pattern reference: *"build it the way we did it over there."* |
| **Reference directory** | Any folder becomes a browsable read-only root: its files come in as context **and** the read tools (source files, codebase search, directory listing, document reads) reach into it on demand via a `[Name]` path prefix. No map is built — it's a searchable, listable tree. |
| **Reference wiki** | An Azure DevOps or GitHub wiki page tree — titles, paths and sections, enumerated once via the platform API and cached — so the model knows what documentation exists and can fetch pages by path. |

**None of them can ever be written to.** Every mutation tool is bounded to the working repo; reference roots are read-only by construction.

### The multi-file Coordinator

For a build of roughly **six or more new files**, the assistant is guided to use the Coordinator instead of writing the files one at a time.

- **The plan comes first** — the assistant supplies a file manifest (name, type, path, purpose, dependencies) before any code is written.
- **It generates the files in dependency order**, across independent worker sessions, so each file is written knowing the signatures of the ones it depends on. Workers run on the lower-cost models in your worker pool.
- **It retries failures**, and anything still failing is listed so the build can be resumed.
- **It checks each phase** with a build, test and security check (plus a specification check when you supplied one), and the Trust Engine also runs as **Self-verify** directs.
- **A large build runs as sequential phases**, one call per phase, with a cumulative manifest at `{repo}/.coda/task_manifest.json` — per-phase confidence, band and summary, open issues, and a recovery audit trail.
- **An interrupted build resumes.** Load the manifest and resume: failed and pending files are retried, finished ones are left alone.
- **Where the files land** — straight into the repository when **Write to Repo** is on (backed up and diffable like any other write); otherwise into a timestamped session folder under `MyDocuments/Codayak/Documents/`, so you can ask for a large build without a repo loaded.

### The research panel

One question, answered several ways on purpose — because the failure mode of a single line of reasoning is latching onto the first plausible-but-wrong path.

- **It fans one question across up to 10 independent worker models** (0–10, default 6; `0` switches the tool off entirely), each given a **different analytical framing** from a set of ten: the simplest solution, failure modes, first principles, an adjacent-field expert, the steelmanned opposite, the pragmatist on a deadline, long-term maintainability, evidence-vs-unknowns, the user's lens, and a hybrid-seeking synthesiser. Temperatures are spread across the cohort from conservative (0.2) to exploratory (1.0).
- **Varying the *framing* is the point** — a temperature spread alone re-rolls the same argument, whereas making one worker hunt for failure modes while another argues the opposite case is what actually widens the search of the problem space.
- **Each worker can research its own angle.** The cohort gets the read-only tools — source files, codebase search, documents, web search — under the same toggles and repo read-gate as your main session, so a perspective can be evidenced rather than recalled.
- **It deliberately does not pick a winner.** Every labelled perspective comes back to the **main chat model** — the only participant with the full conversation context — to compare where the angles agree and conflict, discard the weak arguments, and recommend the best next step or combination, citing which angles it drew on. Workers that fail or time out are reported, not silently dropped. Nothing is written to disk: the output is a deliberation brief, not an artefact.
- **When it runs** — on an explicit request to research or compare approaches, on a request to design an app or draft a spec/requirements/architecture document, and otherwise under the four-level **Use without being asked** choice for unprompted use: **User Prompted** *(the default — never on its own)*, **Conservative** (only when genuinely stuck), **Standard** (also before consequential or hard-to-reverse decisions) and **Pedantic** (also whenever a decision has more than one plausible approach). The two explicit-request paths always work regardless of the dial.
- **It runs on your workers** — lower-cost models that run background tasks — and **live progress streams per perspective** as each worker lands.
- **Unprompted use is off by default.** **Use without being asked** starts at **User Prompted**. Raise it to Conservative to allow the panel for genuine impasses and high-stakes forks.

All of it is configured in **Settings → Tools**, in the *Research Panel* box below the tool-call limits.

### The tool suite

106 tools, plus 37 Azure DevOps and GitHub tools and 5 Team Mode delegation tools when those features are active — 148 callable tools in all, plus the tools of any MCP servers you add — each category individually toggleable in **Settings → Tools**.

| Category | What's in it |
|---|---|
| **Read** | Source files, bounded line ranges, codebase search, type details, working sets, directory listings, and **image files** (`ReadImage` — screenshots, diagrams, mock-ups, for a vision-capable model) — across the active repo, reference repos and attached directories. Result caps scale with your model's context window, every result carries a `[Context: 68% of 1,000,000 tokens used]` trailer so the model can pace itself, and once the window passes the **Reclaim fill percent** mark Codayak reclaims tool output it has already acted on (tool-result elision) — a long tool-heavy turn cannot walk the request over the provider's limit. Before every provider call Codayak counts the request's tokens and enforces an input token budget: it shrinks the request in a fixed order, or refuses it, rather than send it over the limit, and a long loop gets a context checkpoint — one tool-free round where the model writes a note to itself — so the task keeps going. Thresholds live in **Settings → Tools → Advanced**. |
| **Modify** | Patch, create, move, copy, delete — files and directories. Write-gated, path-bounded, always backed up first. |
| **Git** | `GitStatus`, `GitDiff`, `GitLog` and `GitBranch` show the branch, what changed, the history and the branches of your repository; with **Write to Repo** on, `GitBranch` creates and switches branches and `GitCommit` commits the files you name or the files this session changed — never the whole folder, never an amend, never a push. Push, pull, fetch, merge, rebase, reset, stash and tags are not offered. |
| **MCP Servers** | Add a program or a web address under **Settings → Tools → MCP Servers** and the tools it offers join the list, named `mcp__` followed by the server and the tool. Codayak asks before each call (**Run Once**, **Run for This Conversation** or **Do Not Run**), tokens and passwords are written as `{{secret:name}}` placeholders and never saved, and web addresses must use `https://` unless they are on this computer. Sign-in flows and anything other than tools are not supported. |
| **Build & run** | Build, test, run, scaffold test projects, add to solution, arbitrary `dotnet` commands. A console app is run until it exits (no fixed time limit); a GUI or web app is started, read with `ReadProjectOutput` and ended with `StopProject`. |
| **Database** | One `ExecuteSql` tool across five engines, with bundled drivers. |
| **UI testing** | Real Chrome (open/snapshot/click/type/wait, local `file:///` pages, a page-load timeout and your own Chrome switches, with the save-password prompt suppressed) and Windows desktop apps via UI Automation, including a display-level snapshot for dialogs the app does not own. Hover opens tooltips and menus, and a known sequence of steps runs in one call (`DesktopRunSteps`, `BrowserRunSteps`). Credentials are registered with the `/secret` chat command and typed as placeholders — see below. Named test accounts, test databases and test contact details are kept on **Settings → Testing**. |
| **Content & web** | Documents, Office files (Word, Excel and PDF), Mermaid diagrams, image generation and masked image editing (`EditImage`), video generation and analysis, web search, multi-file builds, the research panel. |
| **Workers and results** | `Coda_Workers_Offload` lets the main model hand read-only research, verification, summary and short-decision tasks to workers that run in parallel, and `ReadFullResult` gives back the full text of a large result that a worker digested. Both appear only when their feature is on. |
| **Codayak itself** | `ReadHelpDoc` — the README, user guide and licence, read by the part a question needs (a search text or a line range; a long document asked for whole returns its contents list), so the assistant can answer "how do I…" questions about Codayak. |

### Credentials for UI testing — `/secret`

When a test needs a password, token or MFA code, don't paste it into chat — it would enter the conversation and go to the LLM provider. Type **`/secret <name> <value>`** instead: the message is intercepted before it reaches the conversation, the value is held **in memory only**, and the confirmation shows just the placeholder and how many characters were stored. The assistant then types `{{secret:<name>}}` into the field, or writes it in the connection string of `ExecuteSql`; Codayak substitutes the real value at keystroke time and redacts it from every log and result. A placeholder that doesn't match a registered name is refused rather than typed, so a mistyped name can never look like a wrong password. Register several at once with one `/secret name value` per line. They last for the chat session (surviving the test browser closing or idling out); **`/secret clear`**, Reset Session, Restore Session or exiting Codayak wipes them. Nothing is ever written to disk.

### See and reverse every change

- **Side-by-side diff** — synchronised scrolling, change-to-change navigation, ignore-whitespace, minimap. Non-modal, so you keep chatting.
- **Auto-backup** to `.coda/backups/` before every write; restore any version with one command. Creating a file never silently replaces an existing one — an overwrite has to be explicit, and the previous version is backed up first.
- **Configurable retention** — backups swept after a set window (7 days by default).
- **Cancel really stops it** — cancelling ends the streamed text *and* the tool that is mid-flight: a repo search, a network call, a `dotnet` build/test/run (the child process is killed), or a Coordinator build. The cancelled tool says so in the transcript.
- **A cancelled write is never half a file** — you are left with either the original file or a completed write, and a cancelled directory copy leaves only complete files.

### Learning Memory

Cross-session learning that persists, done by retrieval-augmented prompting over a local store of Codayak's own lessons — on by default; the switch is **Settings → Memory → Enable Learning Memory**.

**Three ways a memory gets created**

| Route | How it happens |
|---|---|
| **Codayak notices** | Repeated tool failures or successive build errors trigger a reflection pass automatically — as does the recovery that follows them, and repeated corrections from you in chat. It works out the lesson without being asked, and logs every create/skip/inject decision as a `[funnel]` line in `app.log`. |
| **You say so in chat** | Start a message with *"remember this"*, *"make a note that…"*, *"that's worth remembering"*. Codayak distils your text into a structured memory, saves it, and confirms the title and resolution. The intent match is deliberately conservative, so be explicit. |
| **You write a description** | **Settings → Memory → Create Memory** — a dialog for composing a longer lesson in plain English at leisure; Codayak distils it into the same structured note. |

**How it behaves**

- **On-device embedding** — memories are stored and embedded on your computer by a small built-in model; a lesson is sent to your LLM provider only when a request uses it.
- **Retrieved by hybrid search, at the moment it matters** — similarity of meaning plus keyword matching, combined into one ranking. On send, a worker model keeps only the lessons that would change what a careful assistant does and at most two go to the model; when a tool, build or test fails, the lessons that match that error are added before the model's next step. The thresholds are under **Settings → Memory**.
- **Judged by outcome, not by how often it is shown** — a lesson is validated when the problem it addressed goes away and contradicted when the same error returns; the model's own citation of a lesson counts too. A lesson injected again and again without ever being cited is demoted.
- **Invisible in the chat** — memory never prints in the conversation or the status bar; **Settings → Memory → Memory Activity** lists what it did.
- **Confidence that tracks reality** — a lesson the model actually applied on a clean turn gains confidence; one that led to a rollback loses it. Proven, recently-used lessons rank higher; stale ones fade over a couple of months.
- **De-duplication and evolution** — a near-duplicate merges into the existing memory, where the model rewrites both into one lesson, and a background **merge / supersede / link** pass (on a worker model) keeps the store tidy as it grows.
- **The Memory tab** — a searchable grid showing the *same* fused score the injector uses, so you can predict what the model will actually see. Edit any memory's title, problem, symptom, resolution and tags; **export** to JSON (sensitive context scrubbed by default, embeddings always stripped) and **import** a colleague's file, merging by semantic similarity; a **Memory health** line (`79 active · 27 archived · 11,303 lessons given · 8.8% cited · 13 rarely cited`) and the *Injected* and *Cited %* columns show whether memory is paying for itself.

### Team Mode

Team Mode is a leader and specialist setup: other Codayak instances — on this machine or across the LAN — become tools of your chat model, each running its own tool-calling loop.

<p align="center">
<img src="docs/images/team-mode.png" alt="A Codayak Leader in Team Mode with its session goal, the invite code, and one connected Specialist listed with its provider and model" width="900">
</p>

- **Every joiner is a callable tool.** Share an invite code; each peer announces its provider, model, context window, enabled tools, repo and specialty. The toolbar names the port (**👥 2 peers (Port: 41833)** / **Team → :41833**) so several leader–specialist pairs on one machine stay distinguishable.
- **Peers have names.** Each Codayak picks a random first name that no other running Codayak is using (change it under **Settings → Team Mode → This Codayak** with **Set** or **⟳**) and shows an avatar — your initials on a colour, or an image you import — on every Team Mode surface: pane rows, page headers, task results and notices. The name belongs to the conversation: it is saved with it, and **Restore Session** takes it back unless another running Codayak on the computer is using it, in which case you get a new free name and one status line says so. **Reset Session** keeps the name, and joining or reconnecting never changes it. If two members of a team share a name, the Leader shows the second as *Mia (2)* for that session only. The leader's assistant can delegate by name.
- **Easy to start.** If the configured port is busy the leader listens on the next free one and says so; invite codes are `codayak://` links (older `coda://` codes still work); status lines use plain stages such as *Inviting peers* and *Specialists working*.
- **Delegated edits land in your panel.** Files a peer changed appear in the leader's **Files Changed** panel with a diff, and the Trust Engine verifies them as part of the change.
- **Delegate asynchronously** — hand a task to the right peer (with an optional role prompt), keep working, collect the result later.
- **Peers really work** — a delegated task runs a full tool loop on the peer: read, patch, build, test — and, on a vision-capable model, *see* the screenshots and images its tools produce.
- **Honest status, not inferred** — every deliverable reports **Complete**, **Partial**, **Blocked** or **Failed** with a one-line rationale, shown on the Team page and marked in the chat by a coloured icon (✅ Complete, ⚠️ Partial or Blocked, ❌ Failed); a failed or cancelled task wakes the leader automatically, and a specialist that proceeded without an answer to a question cannot report Complete.
- **Interruptions are recoverable** — tasks orphaned by a restart are offered back through **↻ Resume Interrupted Tasks…** (never re-run silently), and both sides reconnect on their own after sleep or a network drop.
- **Autonomous mode** — give the leader a goal and it plans the waves, assigns roles, runs peer cross-review and reconciles the result.
- **Multi-repo development** — the leader works the main app's repository while a peer holds a repo it depends on (say, the API the app calls) and implements that half there, with its own source map, builds and tests.
- **Peer-to-peer and encrypted** — peers find each other on your local network or by an invite code, and there is no relay server. Every message is digitally signed, message content is encrypted for the session, and the leader's identity fingerprint travels in the invite code.

### Web search

**Pick a provider first.** `SearchInternet` searches through the provider you choose in **Settings → Web Search**; with none configured it returns *"No web search provider is set up, so add a key in Settings → Web Search."* and no search happens. (A direct URL you hand it is still fetched — that path calls no search API.)

- **LLM Provider** — your chat provider's own server-side web search (Anthropic, OpenAI, xAI, Google). No separate key; the default whenever your LLM provider supports it. Image search is not available this way.
- **Serper · Tavily · SerpAPI · Brave · Microsoft Web IQ** — one API key each, with a **Get an API key** link beside the box. Serper is the default when your LLM provider has no search of its own; SerpAPI surfaces Google's AI Overview first when Google shows one; Microsoft Web IQ returns the relevant passages of each page, so sites that refuse automated browsers no longer block an answer.
- **Google Custom Search** is legacy — shown only to users who already have Google credentials saved, and retired on 1 January 2027.
- **Why it's near-essential** — it is the model's only window onto anything past its training cut-off.

Once configured:

- **Real Chrome renders each result page**, so most anti-bot checks pass and you get the actual content rather than a snippet.
- **Parallel fetches** with off-screen rendering, proxy support, and relevance-trimmed output so less of the context window is used.
- **Image search** for visual-identification work — Codayak attaches downscaled photos for the model to inspect when appearance genuinely matters.

### Image generation

| Provider | Generate | Edit a reference image |
|---|---|---|
| **OpenAI** — gpt-image family | ✅ | ✅ on models probed as edit-capable (Codayak checks once and remembers for 30 days) |
| **Stability AI** — Core, Ultra, SD3, SDXL | ✅ | ✅ |
| **xAI** — Grok Imagine | ✅ | ✅ when the model passes the edit probe |
| **Google** — Gemini image models and Imagen | ✅ | ✅ when the model passes the edit probe |

- **"Let Codayak choose" is the default** — for both the provider and the model. For images, masked edits and video, Codayak chooses for each request by fit and cost, never by the order of a list. It keeps each model's abilities, limits, speed and quality ratings and price, gives the assistant one line for each model your keys offer so it can name the model and say why, and, when it names none, uses the cheapest model of adequate quality that can do what was asked (a starting picture, a verified edit, a mask). A **quality** of draft or final asks for the cheapest or the best. Every result says which model ran and how it was chosen. A blank speech recognition model is chosen for the job in the same way. Pin a provider or model in **Settings → Visual Models** to override it.
- **Text-to-image and image-to-image** — pass a reference image (an attachment, or any image in the repo) and the output follows its composition while applying your prompt. Your original file is never modified, and the result line states the mode, provider, model and reference used, so a silent fallback to plain generation can never pass as an edit.
- **Masked edits (inpainting) with `EditImage`** — erase or repaint one region (rectangles or a mask image) while everything outside it stays pixel-identical. Stability and OpenAI. The right tool when you want *one thing* removed rather than the whole picture re-imagined.
- **`strength` controls how far an edit may depart** from the original (Stability): `0.2`–`0.4` for a faithful touch-up, `0.6`–`0.7` (default `0.65`) for a reinterpretation that keeps the composition, `0.8`+ to treat the reference as loose inspiration.
- **The model sees its own output** — the generated image is attached to the next turn, so the assistant can judge whether it matched the request and regenerate with a corrected prompt, a different strength, or the other provider.
- **It is not an upscaler** — "make it clearer" produces a re-imagined picture at the provider's resolution, not a sharpened copy.
- **Where files land** — `{repo}/Documents/Images/` with a repo loaded and Write to Repo on, otherwise `MyDocuments/Codayak/Documents/session_{timestamp}/Images/`. Output is auto-registered with `.codaignore` so it doesn't pollute later searches.
- **Keys** — Stability has its own key on the Visual Models tab; OpenAI, xAI and Google reuse their key from **Settings → LLM Providers**.

### Video generation and analysis

**Generate — honestly, the limits matter:**

- **Image → video and text → video.** Pass `referenceImageName` to animate a supplied image (xAI Grok Imagine or Google Veo); without it the prompt alone is used. Google Veo is available with `provider=google` once your Google key lists a Veo model.
- **Long jobs are polled, never resubmitted.** The wait grows with the work: **Settings → Visual Models → Generation timeout minutes** (default 15) plus more for each second of video you ask for, or for each minute of footage you send for analysis. Uploads and downloads have no time limit while data is moving. If the job is still running when the wait ends, the tool returns a job id; call GenerateVideo or AnalyseVideo again with `jobId` to collect the result. Codayak never resubmits the same prompt automatically.
- **Longer than one clip.** For a video longer than one clip, the assistant makes the parts itself: each starts from the last frame of the one before (`continueFrom`), it looks at that frame first (`ReadVideoFrame`), and `JoinVideos` joins the parts, with their sound, into one `.mp4`. Frames and joins are made on your computer by Windows, with nothing extra to install.
- **xAI (Grok Imagine)** and **Google Veo** are the wired video endpoints.
- **Roughly 30–90 seconds** per clip, saved as an **`.mp4`**.

**Analyse — `AnalyseVideo`:** point Codayak at a video file and it watches it and returns a **timestamped written description** to reason about — shots, subjects, dialogue, events, quality, cut points, or an answer to a specific question you pose. It runs on **Google Gemini regardless of which chat model you're using**, so it works from any provider. Google bills the analysis per second of footage. A long clip is polled the same way as a generation job, with a job id to collect it if Google is still processing at the deadline.

### Speech and Conversation Mode

Six services, each independently configurable in **Settings → Audio Models**:

| Provider | What it gives you |
|---|---|
| **Deepgram** | TTS **and** STT on one key (Aura-2 / Nova-3) — the recommended default. |
| **ElevenLabs** | TTS and STT with a wide choice of voices. |
| **OpenAI** | TTS plus batch STT. |
| **AssemblyAI** | STT with real-time speaker separation — well suited to the Meeting Assistant. |
| **Azure** | TTS with style and pitch controls, plus STT. |
| **Google (Gemini)** | TTS with 30 built-in voices, plus batch STT, through the Gemini speech models — uses your Google key. |

- **Test voice, searchable pickers, honest status** — every provider section has a **Test Voice** button and (where the provider has a voice list) a **Fetch** button with the same status wording; Azure and ElevenLabs voice lists are kept once fetched, and the voice dropdowns filter as you type.
- **Speech never hides the answer** — if synthesis fails, the reply appears at once as text with a one-line note beneath it.
- **Two independent toggles on the chat toolbar** — 🔊 reads the assistant's replies aloud; 🎙 dictates your message into the input box as you speak, with streaming speech-to-text. Use either on its own.
- **Spoken replies stay speech-friendly automatically.** With read-aloud on, Codayak injects a speech prompt so the reply comes back as natural spoken English — no markdown, no code blocks. Length is set by **Settings → General → Response Style → Speech verbosity** (Concise by default), and code or file contents are only read out at **Detailed**; otherwise they're described in plain words.
- **Conversation Mode — hands-free.** Turn **both** toggles on and Codayak runs the loop: you speak, the transcript accumulates, and after a configurable silence (default **800 ms**) it auto-sends. The reply is spoken back. Saying **"stop"**, **"wait"**, **"cancel"** or **"hang on"** is a command, never a message: Codayak stops speaking and cancels the reply as soon as it hears the word, sends nothing and goes back to listening. Said with more words ("stop, what about Brave?"), the rest becomes your next message. Codayak's own voice is removed from the microphone with Windows' echo cancellation, so on laptop speakers it hears you rather than itself, and it pauses the moment you start talking: what you say then either stops the reply or lets it carry on from where it paused. Replies pause only at the ends of sentences, follow on without gaps, and with ElevenLabs start playing as soon as the first audio arrives.
- **Tunable** — send delay, barge-in minimum, filler words, interrupt words, minimum confidence, automatic send minimum, removing Codayak's own voice, pausing when you start talking, the words to recognise and where long sentences may be split all live under **Settings → Audio Models → Conversation Mode**.
- **Words to recognise** — dictation, Conversation Mode and the Meeting Assistant are all told Codayak's name and the names and terms you list, so speech recognition spells them correctly.

### Meeting Assistant

The 🎤 **Meeting Assistant** section is built to sit in the background during a call: it captures **your microphone and your computer's audio** (everyone else on the call), streams both to your speech provider for a live transcript with speaker diarisation, and distils the conversation into a curated Insights feed rather than a second transcript.

- **Live Transcription** — the verbatim record, one speaker-prefixed line per utterance, with speaker diarisation from your speech provider. **Rename speaker** relabels every past line for that voice, and giving two labels the same name merges them back into one person. After the meeting, **right-click a turn → Replay this block** to hear the audio before deciding who said it — the pick-list offers every attendee the meeting client saw, and you can always type a name instead.
- **Live Insights** — a colour-coded, deduplicated feed distilled every ~45 seconds: **decisions**, **action items**, **open questions**, **risks/blockers**, **claims to verify** and **key points**, each with an owner (where known) and a timestamp.
- **Meeting-type lens** — **General**, **Team Standup**, **Interview**, **Sales / Client Call**, **One-on-One** or **Brainstorm** changes what the Insights feed watches for and how the final summary is shaped. Changeable mid-meeting.
- **Accuracy levers** — fill in **Domain terms** before you start to bias the recogniser toward your jargon. On Microsoft Teams the participant roster and active speaker are read from the call itself — including **your own tile**, which names your microphone channel automatically and excludes anything the mic picks up while you're muted in the meeting. Every speaker you rename becomes ground truth for the summary's attribution.
- **End-of-meeting summary** — **📄 Generate Summary** produces key decisions, action items grouped per person and unresolved questions, in a structure suited to the meeting type; copy it, print it or save it as Markdown or text. The summary is **read-only over your transcript**: it is generated from the final transcript exactly as attributed (the provider's diarisation plus your corrections), with the original live transcript, the meeting roster and your domain terms supplied as context — it never rewrites or re-attributes a line.
- **Optional after-meeting reprocessing** — with **Record meeting for batch diarisation** on (off by default, needs a Deepgram key; in **Settings → Audio Models**), clicking Stop re-transcribes the whole recording in one pass for a markedly cleaner, better-attributed transcript, and lets you **replay any turn's audio** while fixing speaker names. The recording is saved on your computer and sent to Deepgram for that one-pass re-transcription when you click Stop; the kept copy is deleted when the next meeting starts. With the option off nothing is recorded or uploaded after the meeting: the live transcript is final.
- **Insights are optional** — untick **Live insights** for a transcript-only session; the summary still works.

Any configured STT provider works. Deepgram, AssemblyAI and Azure give real-time speaker separation; OpenAI/Whisper transcribes but can't separate speakers.

### Everything else

| | |
|---|---|
| **Skills** | 43 built-in skills ship enabled, including Pull request review, and you can add your own. Codayak picks the skills a request needs in two stages — an embedding-similarity shortlist, then a worker-model decision — keeps them for the conversation and shows them on the Working Folder bar. Skills load on demand (progressive disclosure): only each skill's name and description costs context until it is used; mark a skill **Always apply** to inject it into every conversation instead. Codayak can propose skills of its own only when you turn **Allow Codayak to propose skills** on (off by default), and an **Enable skills** master switch (on by default) turns the whole feature off without deleting anything. |
| **Coding style & PR rules** | Point Codayak at your codebase and it extracts your conventions into a style guide and review rule set, then applies them to every write and every PR review. |
| **DevOps** | Azure DevOps and GitHub — work items, wikis, pull requests. Multiple connections per platform; every tool can name the connection to use, and each Codayak window keeps its own active one. |
| **Updates** | An **Update available** notice offers **Update Now / Later / Release Notes**. Update Now downloads the signed installer, verifies its Authenticode signature (publisher TECHNICHE LABS PTY. LTD.) and only then offers to install. The Microsoft Store edition leaves updates to the Store. |
| **Docs & diagrams** | Mermaid diagrams, Markdown, Word and Excel output; reads attached `.docx` and `.xlsx` and can style from a template. |
| **What it costs to run** | Codayak is free, with no subscription and no metering; your LLM provider bills the tokens you use at its published rate. The cost features are prompt caching (below), context protection — tool-result elision, context compaction of older exchanges and context checkpoints — a skeleton source-code map on large codebases, workers (lower-cost models that run background tasks) and a warning before a large verification run. A self-hosted model costs nothing per token — see the next row. |
| **Local and in-house models** | Run as many local or self-hosted endpoints as you like — **Ollama**, **LM Studio**, **vLLM**, **llama.cpp**, **LocalAI** or your organisation's own gateway — so your code never leaves your network. In **Settings → LLM Providers → Self-Hosted LLMs**, click **Add**, then either click **Find Servers…** to look for model servers on your computer and, when you allow it, your network and fill in the connection, or enter the **Server URL** (for example `localhost:11434`) and choose its **API format**: *OpenAI Chat Completions*, *OpenAI Responses*, *Ollama native*, *Anthropic-compatible* or *Google-compatible*. **Test** checks the connection, **Fetch Models** lists the server's models and reads each one's context window, and the endpoint then appears in the toolbar's provider list under its own name. If an endpoint is removed or unavailable, Codayak falls back to a cloud provider instead of failing the send. How well a model performs depends on how well it handles tool calls. Each server has its own **Reply time limit minutes** (10 by default) for slow models, and a compact prompt keeps requests short for small ones. |
| **Cost control** | On Anthropic, Codayak places the prompt-cache breakpoints itself and requests the 1-hour cache lifetime (TTL) instead of 5 minutes for the stable system prompt and tool definitions, so a coffee break or a Team Mode wait doesn't rebill it from scratch; whether the tail of the conversation also gets the 1-hour lifetime is decided per exchange by an adaptive policy fed by your session's own rhythm. A cache keep-alive — a silent one-token request — covers a long pause on the 5-minute lifetime, a conversation resumed after a long pause is trimmed once before its first message, and a task-list or skill change while the cache is warm travels as a short note instead of rewriting the cache. On OpenAI and xAI a cache routing key — a short code made from the conversation, with none of its text in it — sends a conversation back to the server that holds its prompt cache, and Moonshot's cache writes are counted in the cache figures. On Anthropic models that support it, less-used tools load on demand through the provider's tool search (deferred tool loading), and a large tool result can be replaced by a short digest written by a worker, with the full result retrievable by handle. **Keep-alive pings**, **Keep-alive minimum history tokens** and the other limits are under **Settings → Tools → Advanced**; other providers' automatic caching is read back and accounted for the same way, and `Prompt cache: …` in the log shows it working. |
| **Workers** | Workers run background tasks — the Coordinator, the [research panel](#the-research-panel), memory evolution, rule generation, verification and more. **Settings → Worker Models** lists the *worker models*, the lower-cost models you nominate as usable for workers. A worker is created from one of them when it is needed, joins the worker pool, takes later tasks of that model while it is idle and leaves once it has been unused for a while, so the number of workers is not limited to the number of worker models. The pool routes each task by policy (model routing: Cheapest, Fastest, Best or Balanced) among worker models that meet its needs, never above the main model in price or rank, and runs tasks in parallel within limits you set. A worker model that fails, returns something unusable or reports it is overloaded fails over to the next capable worker model and then to your main model. The main model can also offload read-only tasks to workers, and a follow-up can continue a worker's session. A worker is given your system prompt, the skills its task needs and the lessons that match it (research and verification workers can also search the lessons, read only), so a worker with skills is a specialist kept for matching tasks; three switches under **Settings → Worker Models** turn each part off. Add a worker model under **Settings → Worker Models**: it fills itself in from the model catalogue, **Check This Worker Model** shows which kinds of task it can do, the list shows each worker model's status and what it has done in this session, and **Model Prices** shows what every model costs. |
| **Model catalogue** | **Fetch Latest** pulls each provider's current model list, classifies every model by modality, checks new chat models before they are added, and shows everything in a review window before importing. **Refresh Model Details** checks that each model you already have still answers and updates its details and prices. New models become usable as soon as the provider ships them — no waiting for a Codayak update. |
| **Session continuity** | Auto-save as you work; **Restore Session** brings back the newest exchanges in full, up to a share of the model's context window you choose (a third by default), and distils everything before them into a compact summary — permissions are asked again, your work-item badge comes back, and the session task list, your bookmarks and your name travel with the saved conversation; save or print any conversation (Markdown, plain text or HTML). |
| **Tasks, bookmarks and Operations** | Every conversation has a task list that you and Codayak both keep; the **Tasks** half of the bar above the chat lists the items that are yours, and the rules you set for how the work is done ("stop asking and keep building"), which Codayak keeps for the whole conversation. Bookmark any message and jump between bookmarks from the **Bookmarks** half of the same bar. The **Operations** page in the activity bar shows Codayak's own tasks and scheduled wake-ups, the workers in the pool now with what each has done, and the repository maps. |
| **Comfort** | Dark and light themes, adjustable font size, **Ctrl+F** find-in-conversation, and **Ctrl+±** / **Ctrl+0** zoom in the transcript, one assistant bubble per exchange, a ▼ *Scroll to latest message* button, bookmarks with **Previous** and **Next**, copy that keeps bullets, numbering and code exactly as shown, and right-click **Delete Turn**. |
| **Keyboard shortcuts** | Every shortcut is customisable in **Settings → Hot Keys** — including swapping **Enter** and **Ctrl+Enter** for send versus new line. |
| **Settings you can trust** | Every setting saves as you change it, each save is acknowledged with a timestamped message, and settings that a newer Codayak added are no longer lost when an older build saves the shared settings file. |

---

## Safety and privacy

- **Write to Repo is a switch you control.** Nothing is modified while it's off.
- **Every mutation is backed up and reversible**, and bounded to the working repo.
- **Codayak asks before it touches a database.** It shows the target, the kind of command and the exact SQL, and your answer holds for that kind of command on that database until you reset or restore the session. A test database is read-only unless you untick **Read-only**, and runs without asking only when you tick **Without asking**.
- **Test credentials never enter the conversation.** Registered with `/secret`, held in memory only for the chat session, substituted at keystroke time, redacted everywhere, wiped on Reset Session, Restore Session or exit.
- **Memory is stored locally.** Lessons live in a SQLite file on your machine and are embedded on-device; a lesson's text is sent to your LLM provider only inside a request that uses it.
- **No Codayak server in the middle.** It runs client-side with no account and no server of ours; the code it reads goes only to the LLM provider you configured. Network egress is the LLM API call you configured, plus any optional integration you switch on — and with a local or in-house model on a self-hosted endpoint, even that stays on your network.
- **Eight providers, direct.** We're not a reseller — nobody sits between you and your model.
- **A model in your own Azure resource.** With Microsoft Foundry, the model runs in your Azure subscription. Microsoft states that your prompts and replies are not available to OpenAI or other model providers and are not used to train models without your permission.
- **The only thing Codayak itself sends** is an update check — on startup, then at least once every 24 hours while it runs. The single request carries exactly two values — a random install identifier created at the first update check and the version number — and returns the latest released version so Codayak can tell you when an update is available. It fails silently when offline. Your files, prompts, conversations, keys and machine details are never transmitted.

---

## Licence

Free for **personal and commercial** use. You may not redistribute, modify or reverse-engineer it. Provided "as is", with no warranty.

Third-party licences: **[Third-Party-Licences.md](Third-Party-Licences.md)**

Full terms: **[EULA.md](EULA.md)** · © Techniche Labs Pty Ltd, Australia — [technichelabs.com.au](https://www.technichelabs.com.au/)
