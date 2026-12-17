# AMC — Find files on your computer from an AI chat

With [AMC (Agent MCP Commander)](https://inflow.com.tw/app/amc), you can ask a connected AI assistant to find and read documents in folders you choose. AMC Host runs on the computer where the files live.

[Download the 30-second demo (MP4)](https://raw.githubusercontent.com/inflow-digital/amc-downloads/main/amc-read-only.mp4) — A captioned replay of an isolated test shows what happens before and after you grant read-only access to one folder.

**[Start with the illustrated setup guide](https://inflow.com.tw/app/amc/install)** · [繁體中文](https://inflow.com.tw/app/amc/zh-tw/install) · [Support](https://inflow.com.tw/app/amc/support)

For everyday use, get the installer from your AMC account. **GitHub Releases contains test builds.** There is no production double-click installer yet. You’ll need an email address and a terminal on a Windows, Mac or Linux computer.

## Set up your first computer

1. [Create an account](https://amc.inflow.com.tw/app/amc/signup?lang=en), verify your email and [sign in](https://amc.inflow.com.tw/app/amc/login?lang=en) on the computer you want to connect.
2. Open **Portal → Devices and AI connections → Install and pair AMC Host**. Choose your system. Download the script below, the `amc_commander-….whl` file and `SHA256SUMS` into an empty `Downloads/AMC-install` folder.

   | System | Script | Open a terminal in that folder |
   | --- | --- | --- |
   | Windows | `install.ps1` | In File Explorer, type `powershell` in the address bar and press Enter. |
   | macOS | `install.sh` | In Finder, Control-click the folder and choose **New Terminal at Folder**. |
   | Linux | `install.sh` | Open Terminal and run `cd ~/Downloads/AMC-install`. |

3. Use the [copy buttons in step 2-2](https://inflow.com.tw/app/amc/install) for your system. Check both SHA-256 values against `SHA256SUMS` before installing. If either differs, stop and download a fresh set.
4. Under **Pair a new device**, name the computer and create a single-use code. Enter it in the pairing command on your computer, never in an AI chat. Run the service command in the guide. Refresh the device card and look for the Host version.
5. **Pairing alone does not grant access.** Create a folder called `AMC-demo` with a text file named `hello.txt` containing `Hello from my computer`. On the device card, change **Off** to **Read**, add only that folder’s full path and click **Save permissions**.

## Connect and try it

If your client supports custom connections, use **Add custom connector** in Claude or **Add custom MCP server** in ChatGPT. Enter `https://amc.inflow.com.tw/mcp`, keep OAuth enabled and confirm your account on the AMC approval page before choosing **Allow**. [Step 4 has screenshots and instructions for Codex CLI and Claude Code](https://inflow.com.tw/app/amc/install).

Claude Free allows one custom connector. If the option is unavailable, check your existing connectors and plan before changing anything. For Gemini CLI, see the [AMC extension](https://github.com/inflow-digital/amc-gemini-cli) (instructions in Traditional Chinese).

Start a new chat, select AMC and replace the bracketed text with the path you approved:

> Use AMC to list my devices. On my new computer, read hello.txt in [full path to AMC-demo] and quote the first line.

You should see `Hello from my computer`. Keep the computer awake and online while using it.

## Troubleshooting and access

- **Linux disconnects after logout?** If setup reported `could not enable linger`, see the Linux service instructions in the [setup guide](https://inflow.com.tw/app/amc/install).
- **Access denied?** Device access defaults to Off. Check the selected computer, saved folder path and Read permission. You don’t need Full for this example.
- **Need to edit files?** Standard permits writing. Full also allows commands as your OS user; folder restrictions do not limit those commands.
- **Done testing?** Revoke the AI connection under **Devices and AI connections**. This disconnects the client but does not uninstall Host. For removal help, contact [support](https://inflow.com.tw/app/amc/support). [Privacy notice](https://inflow.com.tw/app/amc/privacy)

## For testers only

This repository distributes binaries, not application source code. [Release notes and checksums](https://github.com/inflow-digital/amc-downloads/releases):

- [Windows x64 0.11.2 test](https://github.com/inflow-digital/amc-downloads/releases/tag/windows-v0.11.2-test): unsigned command-line executable. Pairing and scheduled-task behavior have not been fully verified.
- [Android 0.3.2 test](https://github.com/inflow-digital/amc-downloads/releases/tag/android-v0.3.2-test): debug-signed APK, not a Google Play release. Requires a compatible relay and pairing code.
