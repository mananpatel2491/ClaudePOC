# LLM Knowledge Base Setup Guide
### Based on Andrej Karpathy's LLM Knowledge Base Concept
**Platform:** Windows | **Tool:** Claude Code + Graphify  
**Purpose:** Set up a local AI-powered knowledge base that compiles raw source material into a queryable wiki you can interrogate in plain English.

---

## System Requirements

- **OS:** Windows 10 or Windows 11
- **Terminal:** PowerShell 5.1 or later (built into Windows — search "PowerShell" in Start Menu)
- **Account:** Claude Pro, Max, Teams, or Enterprise account (free tier does not include Claude Code)
- **Internet:** Required for Claude Code API calls
- **Corporate proxy / SSL inspection:** If your laptop runs Netskope, Zscaler, BlueCoat, or any SSL-intercepting agent, additional certificate steps are required — covered in the Troubleshooting section below
- **Disk space:** ~500MB free recommended
- **RAM:** 8GB or more recommended

---

## Overview of What You Are Installing

| Tool | Purpose |
|---|---|
| Python 3.9+ | Required by Graphify |
| Node.js 18 LTS+ | Required by Claude Code (native installer) and agent-browser |
| Git for Windows | Required internally by Claude Code on Windows |
| Claude Code | AI agent that runs in your terminal and processes the knowledge base |
| Graphify | Claude Code skill that indexes your raw/ folder into a knowledge graph |

---

## Section 1 — Verify Existing Prerequisites

Open PowerShell and run each command to check what is already installed.

### 1.1 Check Python
**Purpose:** Confirm Python is installed and is version 3.9 or higher.
```powershell
python --version
```
**Expected output:** `Python 3.x.x`  
If missing: Download from https://www.python.org/downloads/ — during install, check ✅ **"Add Python to PATH"** on the first screen.

---

### 1.2 Check Git
**Purpose:** Confirm Git for Windows is installed. Claude Code requires it internally on Windows.
```powershell
git --version
```
**Expected output:** `git version 2.x.x.windows.x`  
If missing: Download from https://git-scm.com/download/win — use all default settings during install.

---

### 1.3 Check Node.js and npm
**Purpose:** Confirm Node.js runtime and npm package manager are present.
```powershell
node --version
npm --version
```
**Expected output:** `v22.x.x` and `10.x.x` or higher  
If missing: Download LTS version from https://nodejs.org/ — use all default settings.

---

### 1.4 Check Claude Code
**Purpose:** Confirm Claude Code CLI is installed.
```powershell
claude --version
```
**Expected output:** `2.x.xx (Claude Code)`  
If missing: Proceed to Section 2.

---

## Section 2 — Install Claude Code

### 2.1 Install via WinGet (Recommended on Windows)
**Purpose:** Install the Claude Code binary using Windows package manager. This is the most reliable method on Windows, especially on managed corporate laptops.

> ⚠️ **Do not use the PowerShell one-liner installer (`iwr`) on corporate laptops.** SSL inspection tools like Netskope will block it with a `SELF_SIGNED_CERT_IN_CHAIN` error. Use WinGet instead.

```powershell
winget install Anthropic.ClaudeCode
```

---

### 2.2 Verify installation
**Purpose:** Confirm Claude Code installed correctly and is on PATH. Open a **new** PowerShell window first — PATH only updates in a new session.
```powershell
claude --version
```

If you get "command not found", add it to PATH manually:
```powershell
[Environment]::SetEnvironmentVariable("PATH", $env:PATH + ";$env:USERPROFILE\.local\bin", "User")
```
Then close and reopen PowerShell and retry.

---

### 2.3 Authenticate Claude Code
**Purpose:** Link Claude Code to your Anthropic account via browser OAuth.

> ⚠️ **If Chrome is not your default browser**, set it explicitly before running `claude` — otherwise the auth tab may open in a browser that blocks the OAuth flow.

```powershell
$env:BROWSER = "C:\Program Files\Google\Chrome\Application\chrome.exe"
claude
```

A browser tab will open. Sign in with your Claude Pro/Max/Teams account and approve access. Return to the terminal when done.

---

## Section 3 — Resolve Corporate SSL Inspection (Netskope / Zscaler)

Skip this section if you are on a personal laptop without corporate security software.

### 3.1 Identify the corporate CA certificate
**Purpose:** Find the root CA certificate that your SSL inspection tool installed on your machine. This is what causes `SELF_SIGNED_CERT_IN_CHAIN` errors.
```powershell
Get-ChildItem Cert:\LocalMachine\Root | Where-Object { $_.Subject -like "*Netskope*" }
```

> ⚠️ **Replace `*Netskope*` with your actual vendor name** if you use a different tool — common ones are Zscaler, BlueCoat, Symantec, Forcepoint, Cisco. Check the full list output if unsure:
```powershell
Get-ChildItem Cert:\LocalMachine\Root | Select-Object Subject, Thumbprint | Sort-Object Subject
```

---

### 3.2 Export the certificate
**Purpose:** Export the CA cert from the Windows certificate store to a file Node.js can read.

> ⚠️ **Replace `THUMBPRINTHERE` with the actual thumbprint** from the output of Step 3.1 — no spaces in the thumbprint string.

```powershell
$cert = Get-ChildItem Cert:\LocalMachine\Root | Where-Object { $_.Thumbprint -eq "THUMBPRINTHERE" }
Export-Certificate -Cert $cert -FilePath "$env:USERPROFILE\netskope-ca.cer" -Type CERT
```

---

### 3.3 Convert certificate to PEM format
**Purpose:** Node.js requires PEM format, not the binary .cer format Windows exports by default.
```powershell
certutil -encode "$env:USERPROFILE\netskope-ca.cer" "$env:USERPROFILE\netskope-ca.pem"
```

---

### 3.4 Set NODE_EXTRA_CA_CERTS permanently
**Purpose:** Tell Node.js (and Claude Code) to trust the corporate CA for all future sessions. Setting it as a permanent User variable means you never need to do this again.
```powershell
[Environment]::SetEnvironmentVariable("NODE_EXTRA_CA_CERTS", "$env:USERPROFILE\netskope-ca.pem", "User")
```

Close and reopen PowerShell, then verify it is set:
```powershell
$env:NODE_EXTRA_CA_CERTS
```
Expected output: path to your `netskope-ca.pem` file.

---

## Section 4 — Create the Knowledge Base Folder Structure

### 4.1 Create project folder
**Purpose:** Create a dedicated folder for your knowledge base project. You can create multiple KB folders for different domains (e.g. `lwm2m-kb`, `ota-kb`, `aota-kb`).

> ⚠️ **Replace the base path below with your actual username and preferred location.** The example uses a OneDrive path — any local or OneDrive path works, but be aware OneDrive may sync large wiki files continuously in the background.

```powershell
$base = "C:\Users\YOUR_USERNAME\OneDrive\YOUR_FOLDER\lwm2m-kb"

New-Item -ItemType Directory -Path "$base\raw"
New-Item -ItemType Directory -Path "$base\wiki"
New-Item -ItemType Directory -Path "$base\outputs"
```

---

### 4.2 Verify folder structure
**Purpose:** Confirm all three subfolders were created.
```powershell
Get-ChildItem $base
```
Expected: three folders — `raw`, `wiki`, `outputs`.

---

## Section 5 — Install Graphify

### 5.1 Install the Graphify Python package
**Purpose:** Install Graphify, the tool that indexes your raw/ folder into a knowledge graph.

> ⚠️ **The PyPI package name is `graphifyy` (double y)** — not `graphify`. The CLI command is still `graphify`. Using the single-y name will install a different unrelated package.

```powershell
pip install graphifyy
```

---

### 5.2 Install Graphify as a Claude Code skill
**Purpose:** Register Graphify as a `/graphify` slash command inside Claude Code so you can trigger it from the Claude Code prompt.
```powershell
graphify install
```

---

### 5.3 Install Office file support
**Purpose:** Enable Graphify to process `.docx` and `.xlsx` files. Without this, office files in raw/ are silently skipped.
```powershell
pip install "graphifyy[office]"
```

---

### 5.4 Verify Graphify installation
**Purpose:** Confirm Graphify CLI is working correctly.
```powershell
graphify --help
```
Expected: list of available commands including `install`, `hook`, `claude`, `codex` etc.

---

## Section 6 — Create CLAUDE.md Schema File

**Purpose:** The `CLAUDE.md` file tells Claude what your knowledge base is about, how to structure the wiki, and how to answer queries. It lives in the root of your KB folder (not inside `raw/`).

> ⚠️ **This file must be customized to your domain.** The example below is tailored to LwM2M / automotive OTA. Replace domain, key concepts, and internal source descriptions with your own project context before saving.

```powershell
notepad "$base\CLAUDE.md"
```

Paste and customize the following template:

```markdown
# Knowledge Base — [YOUR PROJECT NAME]

## Purpose
This is a living technical knowledge base for [YOUR TEAM/PROJECT].
The LLM reads raw/ source material, compiles and maintains wiki/, and answers
queries in plain English. Never modify raw/. Always write outputs to wiki/ or outputs/.

## Domain
- [Primary technology or protocol]
- [System or platform name]
- [Relevant standards or specifications]
- [Regulatory context if applicable]

## Folder Structure
- raw/       — Source material. Specs, PDFs, HTML exports, internal docs. Never modified.
- wiki/      — LLM-maintained. Compiled summaries, concept pages, index.
- outputs/   — Query answers, reports, briefings filed back here.

## Wiki Rules
- Every wiki page starts with a one-paragraph plain-English summary.
- Use flat .md files. No deep nesting.
- Every page links back to its source file in raw/.
- Maintain wiki/index.md as the master table of contents.
- Flag gaps or missing coverage in wiki/gaps.md.

## Key Concepts to Track
- [Concept 1]
- [Concept 2]
- [Concept 3]

## Query Behavior
- Answer in plain English first, then cite the source file from raw/.
- If a concept spans multiple sources, synthesize and note all sources.
- If a topic is not covered in the wiki, say so explicitly and add it to wiki/gaps.md.
- Prefer precision over completeness. Flag uncertainty clearly.

## Internal Sources
- Internal docs may be marked with filename prefix "internal-" for easy identification.
- Internal specifications take precedence over public documentation when there is a conflict.
```

---

## Section 7 — Populate the raw/ Folder

**Purpose:** Seed your raw/ folder with source material. This is the input the AI will read and compile into the wiki.

### What to put in raw/

| Content type | Examples |
|---|---|
| Public specifications | Protocol specs, standards PDFs, RFCs |
| Vendor documentation | GitHub READMEs saved as HTML, product docs |
| Internal architecture docs | `.docx`, `.pdf` exports from Confluence/SharePoint |
| Requirements documents | Feature specs, interface specs |
| Reference links | A `.md` file listing live URLs for sources not saved locally |
| Your own notes | Any `.md` or `.txt` files |

**The only rule:** Never edit files once they are in `raw/`. Drop updated versions alongside originals with a version suffix.

---

### 7.1 Set the raw path variable
**Purpose:** Store the raw/ path in a variable so download commands are shorter.

> ⚠️ **Replace the path with your actual username and folder location.**

```powershell
$raw = "C:\Users\YOUR_USERNAME\OneDrive\YOUR_FOLDER\lwm2m-kb\raw"
```

---

### 7.2 Download public source files
**Purpose:** Pull public specification PDFs directly into raw/ using curl.exe.

> ⚠️ **Use `curl.exe` not `curl`** — on PowerShell 5.1, `curl` is an alias for `Invoke-WebRequest` which does not support the SSL flags needed on corporate laptops. The `.exe` suffix forces the real curl binary.

> ⚠️ **On corporate laptops, always include both SSL flags** shown below. Omitting `--ssl-no-revoke` causes a `CERT_TRUST_REVOCATION_STATUS_UNKNOWN` error even when the CA cert is trusted.

Example download command pattern:
```powershell
curl.exe --cacert "$env:USERPROFILE\netskope-ca.pem" --ssl-no-revoke -o "$raw\filename.pdf" "https://example.com/document.pdf"
```

---

### 7.3 Save web pages manually
**Purpose:** For pages that cannot be downloaded as PDF, save them as HTML snapshots.

In Chrome: Open the URL → `Ctrl+S` → select **"Webpage, HTML Only"** → save directly into your `raw/` folder.

> ⚠️ **Chrome creates a companion `_files` folder** alongside each saved HTML. Delete these empty asset folders after saving — they add noise to the graph:
```powershell
Remove-Item "$raw\PAGENAME_files" -Recurse -Force
```

---

### 7.4 Verify raw/ contents
**Purpose:** Confirm all files landed correctly with reasonable file sizes.
```powershell
Get-ChildItem $raw | Select-Object Name, @{N='Size(KB)';E={[math]::Round($_.Length/1KB,1)}}
```
Any file showing `0` KB is likely an empty folder or failed download — investigate before proceeding.

---

## Section 8 — Build the Knowledge Graph

### 8.1 Launch Claude Code in your KB folder
**Purpose:** Start a Claude Code session pointed at your knowledge base root.

> ⚠️ **Always launch Claude Code from the KB root folder, not from raw/.** Graphify needs to see the CLAUDE.md file at the root level.

```powershell
cd "C:\Users\YOUR_USERNAME\OneDrive\YOUR_FOLDER\lwm2m-kb"
claude
```

---

### 8.2 Run Graphify — initial index
**Purpose:** First-time indexing of all files in raw/. This reads every file, extracts concepts and relationships, and builds a persistent knowledge graph. **This is the expensive step — expect 30,000-60,000 tokens and 5-15 minutes depending on folder size.**
```
/graphify ./raw
```

---

### 8.3 Run Graphify — incremental update
**Purpose:** After adding new files to raw/, use `--update` to process only new or changed files. Previously indexed files are skipped via SHA256 cache — you only pay tokens for what is new.
```
/graphify ./raw --update
```

> ℹ️ **Token cost comparison:**  
> First full index: ~36,000 tokens (one time)  
> Adding 1 new PDF: ~3,000-5,000 tokens  
> Querying the wiki: Very cheap — reads compressed graph, not raw files

---

### 8.4 Verify graph output
**Purpose:** Confirm Graphify created the expected output files.

After the run completes, check that `graphify-out/` exists in your KB root containing:

```
graphify-out/
├── graph.html        ← interactive visual graph (open in browser)
├── graph.json        ← persistent queryable graph
├── GRAPH_REPORT.md   ← plain English summary of what was found
└── cache/            ← SHA256 cache for incremental updates
```

---

## Section 9 — Query the Knowledge Base

### 9.1 Orientation query (run first each session)
**Purpose:** Confirm Claude is reading the graph correctly and get a summary of what is indexed.
```
What are the most important concepts in this knowledge base based on GRAPH_REPORT.md?
```

---

### 9.2 Save query responses to outputs/
**Purpose:** File answers back into the knowledge base for future reference. Ask Claude Code to write directly — no copy/paste needed.
```
Save this response to outputs/query-DESCRIPTIVE-NAME.md
```

---

### 9.3 Query response time expectations

| Query type | Expected time |
|---|---|
| Simple factual lookup | 15-30 seconds |
| Cross-document synthesis | 1-3 minutes |
| Gap analysis (reads everything) | 3-5 minutes |
| First query of a session (cold start) | Always slightly slower |

> ℹ️ **For live demos:** Run all queries the night before and save outputs to `outputs/`. During the demo, walk through saved results and run one fresh query live to prove it is real.

---

## Section 10 — Health Check

**Purpose:** Run before any important demo or after adding significant new content. Catches stale links, missing index entries, and coverage gaps.

At the Claude Code prompt:
```
Read wiki/index.md and all files in wiki/. Check for: 
1. Pages listed in index.md that do not exist as files
2. Concepts mentioned in raw/ sources that have no wiki page
3. Internal links between wiki pages that are broken
4. Any topic in CLAUDE.md Key Concepts that has no wiki coverage
Report findings and save the report to outputs/health-check.md
```

---

## Troubleshooting Reference

| Error | Cause | Fix |
|---|---|---|
| `iwr` installer fails with SSL error | Netskope/proxy blocking installer | Use `winget install Anthropic.ClaudeCode` instead |
| `claude` not found after install | PATH not updated | Open new PowerShell window; or add `~\.local\bin` to PATH manually |
| `SELF_SIGNED_CERT_IN_CHAIN` on `claude` launch | NODE_EXTRA_CA_CERTS not set | Re-run Section 3 — set permanently |
| `CERT_TRUST_REVOCATION_STATUS_UNKNOWN` on curl | Missing `--ssl-no-revoke` flag | Add `--ssl-no-revoke` to all curl.exe commands |
| `curl` command not recognized | Using `curl` alias instead of real binary | Use `curl.exe` (with .exe suffix) in PowerShell |
| Office files skipped by Graphify | Office extras not installed | Run `pip install "graphifyy[office]"` |
| `--update` interrupted by token limit | Large file exceeded context window | Re-run same command — cache resumes from interruption |
| `_files` folders in raw/ | Chrome companion folders from HTML save | Delete with `Remove-Item "$raw\FOLDERNAME_files" -Recurse -Force` |
| `11% until auto-compact` warning | Context window filling up | Save outputs to disk before reaching 80% |

---

## Folder Structure Reference

```
lwm2m-kb\                        ← KB root, launch claude from here
├── CLAUDE.md                    ← Domain schema, query rules, wiki instructions
├── raw\                         ← Source material inbox, never edited
│   ├── public-spec.pdf
│   ├── internal-architecture.docx
│   ├── reference-links.md
│   └── ...
├── wiki\                        ← AI-maintained, do not edit manually
│   ├── index.md
│   ├── gaps.md
│   └── ...
├── outputs\                     ← Query responses filed back here
│   ├── query1-dm-campaign-e2e.md
│   └── ...
└── graphify-out\                ← Created by Graphify, do not edit
    ├── graph.html
    ├── graph.json
    ├── GRAPH_REPORT.md
    └── cache\
```

---

## Multiple Knowledge Base Projects

You can maintain independent KB folders for different domains. Each has its own `CLAUDE.md`, `raw/`, `wiki/`, and graph. Run Claude Code from whichever root folder you need that session.

```
AI POCs\
├── lwm2m-kb\       ← LwM2M Device Management
├── aota-kb\        ← AOTA Offboard Server
├── cmgmt-kb\       ← Campaign Management UI
├── rbota-kb\       ← Redbend OTA
└── ota-kb\         ← General OTA platform
```

---

*Guide authored during live setup session. Commands verified on Windows 11, PowerShell 5.1, behind Netskope SSL inspection.*
