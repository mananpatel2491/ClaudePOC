# LLM Knowledge Base Setup Guide
### Based on Andrej Karpathy's LLM Knowledge Base Concept
**Platform:** Windows | **Tool:** Claude Code + Graphify  
**Purpose:** Set up a local AI-powered knowledge base that compiles raw source material into a queryable wiki you can interrogate in plain English.

---

## System Requirements

- **OS:** Windows 10 (build 17763 or later) or Windows 11
- **Terminal:** PowerShell 5.1 or later (built into Windows — search "PowerShell" in Start Menu)
- **Account:** Claude Pro, Max, Teams, or Enterprise account (free tier does not include Claude Code)
- **Internet:** Required for Claude Code API calls
- **Corporate proxy / SSL inspection:** If your laptop runs Netskope, Zscaler, BlueCoat, or any SSL-intercepting agent, additional certificate steps are required — covered in Section 3
- **Disk space:** ~500MB free recommended
- **RAM:** 8GB or more recommended

---

## Overview of What You Are Installing

| Tool | Purpose |
|---|---|
| Python 3.9+ | Required by Graphify |
| Node.js 18 LTS+ | Required by Claude Code |
| Git for Windows | Required internally by Claude Code on Windows |
| Claude Code | AI agent that runs in your terminal and processes the knowledge base |
| Graphify | Claude Code skill that indexes your raw/ folder into a knowledge graph |

> ℹ️ **All installations in this guide use `winget`** — the Windows Package Manager built into Windows 10/11. No manual downloads or installer wizards required. If `winget` is not available on your machine, install it by searching for "App Installer" in the Microsoft Store.

---

## Section 1 — Verify Existing Prerequisites

Open PowerShell and run each command to check what is already installed. Note which ones return a version number and which throw an error — install only what is missing.

### 1.1 Check Python
```powershell
python --version
```
**Expected:** `Python 3.x.x` (3.9 or higher)

---

### 1.2 Check Git
```powershell
git --version
```
**Expected:** `git version 2.x.x.windows.x`

---

### 1.3 Check Node.js and npm
```powershell
node --version
npm --version
```
**Expected:** `v22.x.x` and `10.x.x` or higher

---

### 1.4 Check Claude Code
```powershell
claude --version
```
**Expected:** `2.x.xx (Claude Code)`

---

## Section 2 — Install Missing Prerequisites

> ⚠️ **After every installation, close and reopen PowerShell before verifying.** Environment variables including PATH only refresh in a new terminal session. Verifying in the same window that ran the install will give a false "not found" error.

---

### 2.1 Install Python

**Purpose:** Python runtime required by Graphify.

> ⚠️ **The command below installs the latest Python 3.x.** If your project requires a pinned version (e.g. 3.11), replace `Python.Python.3` with `Python.Python.3.11` before running.

```powershell
winget install Python.Python.3 --source winget
```

Open a **new** PowerShell window and verify:
```powershell
python --version
pip --version
```

---

### 2.2 Install Git for Windows

**Purpose:** Git is required internally by Claude Code on Windows. Claude Code will fail to launch without it — this is not optional even if you do not use Git for version control.

```powershell
winget install Git.Git --source winget
```

Open a **new** PowerShell window and verify:
```powershell
git --version
```

---

### 2.3 Install Node.js LTS

**Purpose:** Node.js runtime required by Claude Code. npm (Node Package Manager) is bundled with Node.js — no separate install needed.

```powershell
winget install OpenJS.NodeJS.LTS --source winget
```

Open a **new** PowerShell window and verify:
```powershell
node --version
npm --version
```

---

### 2.4 Install Claude Code

**Purpose:** The AI agent CLI that powers the knowledge base. Runs in your terminal, reads your files, and answers queries in plain English.

> ⚠️ **Do not use the PowerShell one-liner installer (`iwr -useb https://claude.ai/install.ps1 | iex`) on corporate laptops.** SSL inspection tools like Netskope will block it with a `SELF_SIGNED_CERT_IN_CHAIN` error. Use winget instead — it is the recommended method on Windows.

```powershell
winget install Anthropic.ClaudeCode --source winget
```

Open a **new** PowerShell window and verify:
```powershell
claude --version
```

If `claude` is not found after reopening, manually add it to PATH:
```powershell
[Environment]::SetEnvironmentVariable("PATH", $env:PATH + ";$env:USERPROFILE\.local\bin", "User")
```
Close and reopen PowerShell again, then retry `claude --version`.

---

### 2.5 Authenticate Claude Code

**Purpose:** Link Claude Code to your Anthropic account via browser OAuth. Run this once — the token is saved and does not require repeated logins.

> ⚠️ **If Chrome is not your default browser, set it explicitly before running `claude`.** Otherwise the auth tab may open in a browser that blocks the OAuth flow. Replace the path below if Chrome is installed in your user directory instead of Program Files.

```powershell
$env:BROWSER = "C:\Program Files\Google\Chrome\Application\chrome.exe"
claude
```

A browser tab will open. Sign in with your Claude Pro/Max/Teams account and approve access. Return to the terminal when done. Type `/exit` to close the Claude Code session.

---

## Section 3 — Resolve Corporate SSL Inspection (Netskope / Zscaler)

Skip this section if you are on a personal laptop without corporate security software.

If you see errors containing `SELF_SIGNED_CERT_IN_CHAIN` or `SSL certificate error` at any point, work through this section completely before continuing.

---

### 3.1 Identify the corporate CA certificate

**Purpose:** Find the root CA certificate your SSL inspection tool installed on your machine.

```powershell
Get-ChildItem Cert:\LocalMachine\Root | Where-Object { $_.Subject -like "*Netskope*" }
```

> ⚠️ **Replace `*Netskope*` with your actual vendor name** if you use a different tool. Common vendor names are Zscaler, BlueCoat, Symantec, Forcepoint, Cisco. If unsure, list all root CAs and look for your company or security vendor name:
```powershell
Get-ChildItem Cert:\LocalMachine\Root | Select-Object Subject, Thumbprint | Sort-Object Subject
```

---

### 3.2 Export the certificate

**Purpose:** Export the CA cert from the Windows certificate store to a file that Node.js can read.

> ⚠️ **Replace `THUMBPRINTHERE` with the actual thumbprint value** from Step 3.1 output. Copy it exactly with no spaces.

```powershell
$cert = Get-ChildItem Cert:\LocalMachine\Root | Where-Object { $_.Thumbprint -eq "THUMBPRINTHERE" }
Export-Certificate -Cert $cert -FilePath "$env:USERPROFILE\netskope-ca.cer" -Type CERT
```

---

### 3.3 Convert certificate to PEM format

**Purpose:** Node.js requires PEM format — not the binary `.cer` format that Windows exports by default.

```powershell
certutil -encode "$env:USERPROFILE\netskope-ca.cer" "$env:USERPROFILE\netskope-ca.pem"
```

---

### 3.4 Set NODE_EXTRA_CA_CERTS permanently

**Purpose:** Tell Node.js and Claude Code to trust the corporate CA for all future sessions. Setting it as a permanent User variable means you never need to repeat this step on this machine.

```powershell
[Environment]::SetEnvironmentVariable("NODE_EXTRA_CA_CERTS", "$env:USERPROFILE\netskope-ca.pem", "User")
```

Close and reopen PowerShell, then verify it is set:
```powershell
$env:NODE_EXTRA_CA_CERTS
```
Expected output: the full path to your `netskope-ca.pem` file.

---

## Section 4 — Create the Knowledge Base Folder Structure

### 4.1 Create project folder

**Purpose:** Create a dedicated folder for your knowledge base project.

> ⚠️ **Replace `YOUR_USERNAME`, `YOUR_FOLDER`, and `YOUR-PROJECT-kb` with your actual values** before running. The example uses a OneDrive path — any local or OneDrive path works, but note that OneDrive will sync wiki files continuously in the background during indexing.

```powershell
$base = "C:\Users\YOUR_USERNAME\OneDrive\YOUR_FOLDER\YOUR-PROJECT-kb"

New-Item -ItemType Directory -Path "$base\raw"
New-Item -ItemType Directory -Path "$base\wiki"
New-Item -ItemType Directory -Path "$base\outputs"
```

Verify:
```powershell
Get-ChildItem $base
```
Expected: three folders — `raw`, `wiki`, `outputs`.

---

### 4.2 Multiple knowledge base projects

You can maintain independent KB folders for different domains. Each has its own `CLAUDE.md`, `raw/`, `wiki/`, and graph. Launch Claude Code from whichever root folder you need that session.

```
AI POCs\
├── lwm2m-kb\       ← LwM2M Device Management
├── aota-kb\        ← AOTA Offboard Server
├── cmgmt-kb\       ← Campaign Management UI
├── rbota-kb\       ← Redbend OTA
└── ota-kb\         ← General OTA platform
```

---

## Section 5 — Create CLAUDE.md Schema File

**Purpose:** The `CLAUDE.md` file tells Claude what your knowledge base is about, how to structure the wiki, and how to answer queries. It lives in the KB root folder — not inside `raw/`.

> ⚠️ **This file must be customized to your domain before use.** The template below is a starting point. Replace the domain description, key concepts, and internal source notes with your own project context. The quality of this file directly affects the quality of wiki output and query answers.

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

## Section 6 — Install Graphify

### 6.1 Install the Graphify Python package

**Purpose:** Install Graphify — the tool that indexes your `raw/` folder into a knowledge graph.

> ⚠️ **The PyPI package name is `graphifyy` with a double y.** The CLI command after install is still `graphify` (single y). Using the single-y package name installs a completely different unrelated package and Graphify will not work.

```powershell
pip install graphifyy
```

---

### 6.2 Install Office file support

**Purpose:** Enable Graphify to process `.docx` and `.xlsx` files. Without this, office files in `raw/` are silently skipped during indexing with no warning shown.

```powershell
pip install "graphifyy[office]"
```

---

### 6.3 Register Graphify as a Claude Code skill

**Purpose:** Register Graphify as a `/graphify` slash command inside Claude Code.

```powershell
graphify install
```

---

### 6.4 Verify Graphify installation

```powershell
graphify --help
```
Expected: list of commands including `install`, `hook`, `claude`, `codex` etc.

---

## Section 7 — Populate the raw/ Folder

**Purpose:** Seed your `raw/` folder with source material. This is the only input the AI reads when building the wiki.

### What to put in raw/

| Content type | Examples |
|---|---|
| Public specifications | Protocol specs, standards PDFs, RFCs |
| Vendor documentation | GitHub READMEs saved as HTML, product docs |
| Internal architecture docs | `.docx`, `.pdf` exports from Confluence/SharePoint |
| Requirements documents | Feature specs, interface specs, parameter tables |
| Reference links | A `.md` file listing live URLs for sources not saved locally |
| Your own notes | Any `.md` or `.txt` files |

**The only rule:** Never edit files once they are in `raw/`. Drop updated versions alongside originals using a version suffix (e.g. `spec-v2.pdf`).

---

### 7.1 Set the raw path variable

> ⚠️ **Replace the path with your actual username and folder location.** You must set this variable at the start of every new PowerShell session where you run downloads — it does not persist between sessions.

```powershell
$raw = "C:\Users\YOUR_USERNAME\OneDrive\YOUR_FOLDER\YOUR-PROJECT-kb\raw"
```

---

### 7.2 Download public source files

**Purpose:** Pull public specification PDFs directly into `raw/` using `curl.exe`.

> ⚠️ **Use `curl.exe` — not `curl`.** In PowerShell 5.1, typing `curl` runs `Invoke-WebRequest` (a built-in alias) which does not support the SSL flags needed on corporate laptops. Adding `.exe` forces the real curl binary.

> ⚠️ **On corporate laptops, always include both `--cacert` and `--ssl-no-revoke` flags.** Omitting `--cacert` causes a certificate trust error. Omitting `--ssl-no-revoke` causes a `CERT_TRUST_REVOCATION_STATUS_UNKNOWN` error even when the cert is correctly installed. Replace `netskope-ca.pem` with your actual cert filename if different.

```powershell
curl.exe --cacert "$env:USERPROFILE\netskope-ca.pem" --ssl-no-revoke -o "$raw\filename.pdf" "https://example.com/document.pdf"
```

On a personal laptop without SSL inspection, the command simplifies to:
```powershell
curl.exe -o "$raw\filename.pdf" "https://example.com/document.pdf"
```

---

### 7.3 Save web pages manually as HTML

**Purpose:** For pages that cannot be downloaded as a file, save them as HTML snapshots directly into `raw/`.

In Chrome: Open the URL → `Ctrl+S` → select **"Webpage, HTML Only"** → save into your `raw/` folder.

> ⚠️ **Chrome creates a companion `_files` folder** alongside each saved HTML file. These are empty asset directories that add noise to the graph. Delete them after saving:
```powershell
Remove-Item "$raw\PAGENAME_files" -Recurse -Force
```

---

### 7.4 Verify raw/ contents

**Purpose:** Confirm all files landed with reasonable file sizes. Any file showing `0 KB` is either an empty folder or a failed download — investigate before proceeding to indexing.

```powershell
Get-ChildItem $raw | Select-Object Name, @{N='Size(KB)';E={[math]::Round($_.Length/1KB,1)}}
```

---

## Section 8 — Build the Knowledge Graph

### 8.1 Launch Claude Code in your KB root

**Purpose:** Start a Claude Code session pointed at your knowledge base root folder.

> ⚠️ **Always `cd` into the KB root folder before running `claude`.** Do not launch from `raw/` or any subfolder. Graphify needs to find `CLAUDE.md` at the root level to load domain context before indexing.

```powershell
cd "C:\Users\YOUR_USERNAME\OneDrive\YOUR_FOLDER\YOUR-PROJECT-kb"
claude
```

---

### 8.2 Run Graphify — initial full index

**Purpose:** First-time indexing of all files in `raw/`. Reads every file, extracts concepts and relationships, builds a persistent knowledge graph.

> ℹ️ **This is the expensive one-time step.** Expect 30,000–60,000 tokens and 5–15 minutes depending on folder size. Do not interrupt it. All subsequent runs are incremental and significantly cheaper.

At the Claude Code prompt:
```
/graphify ./raw
```

---

### 8.3 Run Graphify — incremental update

**Purpose:** After adding new files to `raw/`, process only what is new or changed. Previously indexed files are skipped via SHA256 cache.

```
/graphify ./raw --update
```

> ℹ️ **If `--update` is interrupted** (e.g. token limit hit on a large file), run the same command again. The cache tracks what completed — it resumes from the interruption, not from scratch.

---

### 8.4 Token cost reference

| Action | Approximate token cost |
|---|---|
| First full index of a populated `raw/` | 30,000–60,000 (one time) |
| Adding 1 new spec PDF | 3,000–5,000 |
| Adding 1 large internal `.docx` | 5,000–15,000 |
| Re-run with no new files | Near zero |
| Querying the wiki | Very cheap — reads compressed graph, not raw files |

---

### 8.5 Verify graph output

After the run completes, confirm `graphify-out/` exists in your KB root:

```
graphify-out/
├── graph.html        ← interactive visual graph (open in browser)
├── graph.json        ← persistent queryable graph
├── GRAPH_REPORT.md   ← plain English summary of findings
└── cache/            ← SHA256 cache for incremental updates
```

---

## Section 9 — Query the Knowledge Base

### 9.1 Orientation query — run first each session

**Purpose:** Confirm Claude is reading the graph correctly before running substantive queries.

```
What are the most important concepts in this knowledge base based on GRAPH_REPORT.md?
```

---

### 9.2 Save responses to outputs/

**Purpose:** File query answers back into the knowledge base. Ask Claude Code to write the file directly — no copy/paste needed.

```
Save this response to outputs/DESCRIPTIVE-NAME.md
```

---

### 9.3 Query response time expectations

| Query type | Expected time |
|---|---|
| Simple factual lookup | 15–30 seconds |
| Cross-document synthesis | 1–3 minutes |
| Gap analysis (reads everything) | 3–5 minutes |
| First query of a session (cold start) | Always slightly slower |

> ℹ️ **For live demos:** Run all queries the day before and save outputs to `outputs/`. During the demo, walk through saved results and run one fresh query live to show it is real. This controls pacing and avoids wait times in front of your audience.

---

### 9.4 Context window usage indicator

Claude Code shows `X% until auto-compact` in the corner of the terminal. This tracks how full the session context window is.

- **Under 80%:** No action needed
- **Above 80%:** Save important outputs to disk before it compacts
- **At 100%:** Claude Code auto-summarizes older context — your graph files and outputs on disk are always safe regardless

---

## Section 10 — Health Check

**Purpose:** Run before any important demo or after adding significant new content. Catches stale index entries, broken links, and coverage gaps.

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
| `winget` not recognized | App Installer not present | Install "App Installer" from Microsoft Store |
| `iwr` installer fails with SSL error | Corporate proxy blocking installer | Use `winget install Anthropic.ClaudeCode` instead |
| `python` not found after install | PATH not refreshed | Close and reopen PowerShell |
| `claude` not found after install | PATH not updated | Open new PowerShell; or add `~\.local\bin` to PATH manually |
| `SELF_SIGNED_CERT_IN_CHAIN` on `claude` | `NODE_EXTRA_CA_CERTS` not set | Complete Section 3 and set it permanently |
| `CERT_TRUST_REVOCATION_STATUS_UNKNOWN` on curl | Missing `--ssl-no-revoke` flag | Add `--ssl-no-revoke` to all `curl.exe` commands |
| `curl` not recognized or wrong behavior | Using `curl` alias not real binary | Use `curl.exe` with `.exe` suffix |
| Office files skipped silently by Graphify | Office extras not installed | Run `pip install "graphifyy[office]"` |
| `--update` interrupted by token limit | Large file hit context limit | Re-run same command — cache resumes from interruption |
| `_files` folders appearing in `raw/` | Chrome companion folders from HTML save | Delete: `Remove-Item "$raw\FOLDERNAME_files" -Recurse -Force` |
| Wrong Graphify package installed | Used single-y `graphify` by mistake | `pip uninstall graphify` then `pip install graphifyy` |

---

## Folder Structure Reference

```
YOUR-PROJECT-kb\                 ← KB root — always launch claude from here
├── CLAUDE.md                    ← Domain schema, query rules, wiki instructions
├── raw\                         ← Source material inbox — never edited after filing
│   ├── public-spec.pdf
│   ├── internal-architecture.docx
│   ├── reference-links.md
│   └── ...
├── wiki\                        ← AI-maintained output — do not edit manually
│   ├── index.md
│   ├── gaps.md
│   └── ...
├── outputs\                     ← Query responses and reports saved here
│   ├── query-onboarding-plan.md
│   ├── health-check.md
│   └── ...
└── graphify-out\                ← Created by Graphify — do not modify
    ├── graph.html
    ├── graph.json
    ├── GRAPH_REPORT.md
    └── cache\
```

---

*Guide authored during live setup session. All commands verified on Windows 11, PowerShell 5.1, Node.js v24.14.1, Python 3.13.2, behind Netskope SSL inspection.*
