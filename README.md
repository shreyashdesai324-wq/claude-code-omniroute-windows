# Claude Code and OmniRoute on Windows 11

**Shreyash Desai** · Personal installation notes

I checked the installed tools and traced how Claude Code connects to the local router. Claude Code returned its version and npm listed OmniRoute. The configured endpoint was `http://localhost:20128/v1`. No process was listening on port 20128 during the check, so a successful model response remains unverified.

## 1. Check the laptop

| Tool | Recorded version | PowerShell check |
| --- | --- | --- |
| Claude Code | 2.1.304 | `claude --version` |
| Git for Windows | 2.55.0.windows.3 | `git --version` |
| Node.js | v24.22.0 | `node --version` |
| npm | 11.19.1 | `npm.cmd --version` |
| OmniRoute | 3.8.51 | `npm.cmd list -g omniroute --depth=0` |

These are observed versions. The install commands below can fetch newer releases.

## 2. Install and locate Claude Code

I found these commands in PowerShell history. This is a reconstruction grouped by task. Review the [Claude Code installation instructions](https://code.claude.com/docs/en/setup) before running the installer, which downloads and executes a script.

```powershell
irm https://claude.ai/install.ps1 | iex
where.exe claude
claude --version
```

The executable was in `%USERPROFILE%\.local\bin\claude.exe`. If Windows cannot find it, reopen PowerShell and check that directory before reinstalling.

## 3. Install and start OmniRoute

With Node.js and npm available, these were the installation and launch commands in my history.

```powershell
npm install -g omniroute
omniroute
```

Keep the router running. Open [the local dashboard](http://localhost:20128) on the same computer. Use the dashboard to connect an authorized provider and select an available model. Keep credentials out of Git. See the [OmniRoute package](https://www.npmjs.com/package/omniroute) for project documentation.

## 4. Check the connection

In a second PowerShell window, run the checks below. The first checks for a local listener. The second compares only the endpoint in the existing Claude settings file without printing other settings.

```powershell
Test-NetConnection localhost -Port 20128 -InformationLevel Quiet
$config = Get-Content "$HOME\.claude\settings.json" -Raw | ConvertFrom-Json
$config.env.ANTHROPIC_BASE_URL -eq 'http://localhost:20128/v1'
```

The endpoint comparison returned `True`. A separate listener count returned zero. If the port check fails, inspect the OmniRoute terminal for startup errors and check the port shown there. If the port works but requests fail, check provider access, the selected model and available credits.

## 5. Launch and test

```powershell
claude
```

The Claude history included `/login`, an interactive sign-in command. That alone does not confirm router authentication. For a connection test, try the first example below and check the matching request in the router dashboard.

### Practice prompts

These are new examples. Private conversations, credentials and raw shell history are excluded.

1. “Reply with only OK. Do not read files or run commands.”
2. “Explain how Python collects arguments in def add(a, *b). Trace the total for add(2, 3, 5).”
3. “Review my Student Management System attendance logic for duplicate entries. Suggest three tests before making any edits.”
4. “Help me interpret a failed localhost port check on Windows. Start with read-only diagnostics and explain each result.”

## Verification reports

These images summarize the laptop checks. They were generated from the results and are not original installation screenshots.

![Installed versions](tools.png)

![Router status](router.png)
