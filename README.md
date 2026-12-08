# DeepSeek + Hermes Agent Installation Guide
<p align="center">
  <img src="assets/images/20261204_213008.png" alt="Description" width="180">

<p align="center">
  <strong>Install Hermes Agent and connect it to DeepSeek AI</strong><br>
  A beginner-friendly, cross-platform setup guide.
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Linux%20%7C%20Windows%20%7C%20macOS%20%7C%20WSL2-blue">
  <img alt="Documentation" src="https://img.shields.io/badge/docs-README.md-green">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-purple">
</p>

---

## Table of Contents

- [1. About This Project](#1-about-this-project)
- [2. What You Need](#2-what-you-need)
- [3. Get a DeepSeek API Key](#3-get-a-deepseek-api-key)
- [4. Install Hermes Agent](#4-install-hermes-agent)
  - [Linux, Ubuntu and Debian](#linux-ubuntu-and-debian)
  - [Windows](#windows)
  - [macOS](#macos)
  - [WSL2](#wsl2)
  - [Android Termux](#android-termux)
- [5. Connect DeepSeek to Hermes](#5-connect-deepseek-to-hermes)
- [6. Start Using Hermes](#6-start-using-hermes)
- [7. Useful Commands](#7-useful-commands)
- [8. Code and Documentation Style](#8-code-and-documentation-style)
- [9. Security Best Practices](#9-security-best-practices)
- [10. Troubleshooting](#10-troubleshooting)
- [11. Update and Uninstall](#11-update-and-uninstall)
- [12. Official Resources](#12-official-resources)
- [13. Contributing](#13-contributing)
- [14. License](#14-license)

---

## 1. About This Project

This repository explains how to install **[Hermes Agent](https://github.com/NousResearch/hermes-agent)**, an open-source AI agent developed by Nous Research, and configure **[DeepSeek](https://www.deepseek.com/)** as its model provider.

Hermes Agent is the agent software. DeepSeek supplies the AI model through its API. They are two separate projects that work together.

### What you can learn

- Install Hermes Agent on supported operating systems.
- Configure a DeepSeek API key.
- Select a DeepSeek model in Hermes setup.
- Start a terminal conversation with your agent.
- Diagnose common installation and configuration problems.

> **Note:** This repository is an independent installation guide. It is not an official Nous Research or DeepSeek project and does not contain or redistribute their software.

## 2. What You Need

Before starting, prepare:

- A supported computer or environment.
- An internet connection.
- Git (the official installer lists Git as its only prerequisite for the Linux/macOS/WSL2 quick install).
- A DeepSeek account and API key if you want to use DeepSeek.
- A terminal or PowerShell window.

You may incur API charges when using DeepSeek. Check the current pricing and account limits before making API requests.

## 3. Get a DeepSeek API Key

1. Open the [DeepSeek Platform](https://platform.deepseek.com/).
2. Sign in or create an account.
3. Open the API keys section.
4. Create a new API key.
5. Copy it and store it in a secure password manager.

**Never publish your API key in GitHub, screenshots, source code, or public issues.**

## 4. Install Hermes Agent

Use the installation method for your operating system. Follow the official installation documentation if the commands or supported platforms change.

### Linux, Ubuntu and Debian

Open your terminal and install Hermes using the official installer:

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

Reload your shell:

```bash
source ~/.bashrc
```

If you use Zsh:

```bash
source ~/.zshrc
```

Check the installation:

```bash
hermes --version
```

If the command is not found, open a new terminal and consult the official installation troubleshooting guide.

### Windows

Open **PowerShell**. Use the official Windows installer:

```powershell
iex (irm https://hermes-agent.nousresearch.com/install.ps1)
```

After installation, open a new PowerShell window and verify:

```powershell
hermes --version
```

Native Windows and WSL2 are separate installation environments. Choose the method that matches where you want Hermes to run.

### macOS

Open Terminal and run the official installer:

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

Reload your shell if necessary:

```bash
source ~/.zshrc
```

Verify:

```bash
hermes --version
```

### WSL2

1. Install and open a supported Linux distribution in WSL2.
2. Follow the [Linux installation](#linux-ubuntu-and-debian) steps inside that WSL2 terminal.
3. Reload the shell and verify the command:

```bash
hermes --version
```

### Android Termux

> **Current limitation:** The official Hermes Termux documentation currently says the package is not working reliably. The instructions below use the official `canary` APT channel and may fail. This is a prerelease route, not a stable installation. Use it only if you understand that limitation.

Requirements: the standard Termux app on an Android **aarch64 / ARM64** device. Do not use the desktop/server installer on Termux.

Install the repository tools:

```bash
pkg install curl gnupg
```

Create the keyring directory:

```bash
mkdir -p "$PREFIX/etc/apt/keyrings"
```

Download the official repository key:

```bash
curl -fsSL \
  https://hermes-assets.nousresearch.com/releases/termux/canary/key.asc \
  -o "$PREFIX/etc/apt/keyrings/hermes-agent.asc"
```

Verify the key fingerprint:

```bash
gpg --show-keys --with-fingerprint \
  "$PREFIX/etc/apt/keyrings/hermes-agent.asc"
```

The official documentation lists this primary fingerprint:

```text
C572 B5FD D1A2 9CCF A9A9 12B6 840B E139 156D
```

**Stop if the fingerprint does not match the official documentation. Do not disable signature verification.**

Add the official canary repository:

```bash
printf '%s\n' \
  "deb [signed-by=$PREFIX/etc/apt/keyrings/hermes-agent.asc] https://hermes-assets.nousresearch.com/releases/termux/canary hermes-canary main" \
  > "$PREFIX/etc/apt/sources.list.d/hermes-agent.list"
```

Install the package:

```bash
pkg update
pkg install hermes-agent
```

Configure and launch:

```bash
hermes setup
hermes --tui
```

Android may stop background processes to save battery. Termux support also has feature limitations compared with desktop systems. See the official Termux guide before proceeding.

## 5. Connect DeepSeek to Hermes

After Hermes is installed, start the interactive setup:

```bash
hermes setup
```

Follow the setup prompts:

1. Choose the quick setup option.
2. Select **DeepSeek** as the model provider.
3. Enter your DeepSeek API key.
4. Set the API base URL to:

```text
https://api.deepseek.com
```

5. Select a model supported by your DeepSeek account and the current Hermes provider picker. The DeepSeek integration guide currently lists:

```text
deepseek-v4-pro
```

6. Complete the remaining setup prompts.

> Model names and provider options can change. If the model shown in your account or Hermes picker differs, use the currently supported option in the official documentation.

You can also open the model selection flow later:

```bash
hermes model
```

Do not paste your API key into a public terminal recording, GitHub issue, README, or chat message.

## 6. Start Using Hermes

Start an interactive session:

```bash
hermes
```

Or launch the terminal UI:

```bash
hermes --tui
```

Try a simple prompt:

```text
Hello Hermes. Explain what tools and capabilities are available in my current setup.
```

The tools available to Hermes depend on your configuration, operating system, provider, and enabled permissions. Review tool permissions before allowing the agent to perform actions on your system.

## 7. Useful Commands

| Command | Purpose |
|---|---|
| `hermes --version` | Display installed version |
| `hermes setup` | Configure Hermes |
| `hermes model` | Configure or change the model provider |
| `hermes` | Start an interactive session |
| `hermes --tui` | Start the terminal UI |
| `hermes doctor` | Run diagnostics |
| `hermes update` | Update supported installer-managed installations |

Package-manager-managed installations, such as Termux APT, should be updated using their package manager. Check the official update guide before running update commands.

## 8. Code and Documentation Style

This repository is a documentation-first project. Use the following conventions when editing or contributing.

### Markdown style

- Use one H1 heading (`#`) for the document title.
- Use H2 headings (`##`) for main sections.
- Use H3 headings (`###`) for subsections.
- Keep headings short and descriptive.
- Use fenced code blocks with language identifiers, such as `bash`, `powershell`, `text`, and `json`.
- Use numbered lists for procedures and bullet lists for options.
- Use tables only when they improve readability.
- Keep paragraphs concise and beginner-friendly.
- Use relative links for files inside this repository.
- Check every external link before submitting a change.

### Shell code style

- Use `bash` code fences for Linux, macOS, WSL2, and Termux commands.
- Use `powershell` fences for native Windows commands.
- Put one command or a small logical sequence in each code block.
- Explain what a command does before asking beginners to run it.
- Quote paths and variables when appropriate.
- Do not include real API keys, passwords, tokens, or personal data.
- Prefer official HTTPS download and installation sources.
- Never recommend disabling signature verification or security protections to bypass an installation error.

### Example style

```bash
# Check the installed Hermes version
hermes --version

# Run the interactive setup
hermes setup
```

### File and naming conventions

- Use lowercase file names with hyphens where practical.
- Use `.md` for Markdown documentation.
- Use descriptive names such as `CONTRIBUTING.md` and `SECURITY.md`.
- Keep the README focused on installation and quick-start instructions.
- Put longer platform-specific explanations in separate documentation files when needed.

### Pull request checklist

- [ ] Commands were checked against official documentation.
- [ ] Operating-system labels are correct.
- [ ] Code blocks specify their language.
- [ ] No secrets or API keys are included.
- [ ] Links work.
- [ ] The README renders correctly on GitHub.
- [ ] Limitations and prerelease instructions are clearly labeled.

## 9. Security Best Practices

- Keep your DeepSeek API key private.
- Do not commit `.env` files or local configuration containing secrets.
- Do not share terminal screenshots containing credentials.
- Use official Hermes and DeepSeek websites only.
- Review permissions before enabling tools that can access files, execute commands, or interact with external services.
- Rotate your API key immediately if it is exposed.
- Review API usage and billing from your provider account.

## 10. Troubleshooting

### `hermes: command not found`

- Open a new terminal.
- Reload your shell configuration.
- Check the official installation guide for the correct PATH and installation location.

### DeepSeek authentication error

- Confirm that the API key is correct and active.
- Check that the key belongs to the intended DeepSeek account.
- Check account access, usage limits, and billing.
- Re-run the provider configuration with `hermes model`.

### Model not found

- Check the model name available in your DeepSeek account and Hermes provider picker.
- Confirm the provider and base URL.
- Consult the current DeepSeek integration guide.

### Termux package installation fails

- Remember that the official Termux page currently reports reliability problems.
- Confirm that you are using standard Termux on aarch64 Android.
- Run `pkg update`.
- Verify the repository key fingerprint and repository entry.
- Do not bypass APT signature checks.
- Check the official Termux guide for current status.

### Run diagnostics

```bash
hermes doctor
```

When asking for help, include the operating system, Hermes version, command used, and error message. Remove API keys, tokens, usernames, and other private information first.

## 11. Update and Uninstall

For standard installer-managed installations, consult the official update and uninstall documentation before changing your installation.

For the official Termux APT package:

```bash
pkg update
pkg upgrade hermes-agent
```

To uninstall the Termux package:

```bash
pkg uninstall hermes-agent
```

Uninstalling the package may preserve Hermes configuration, sessions, skills, and memories. Back up anything important and follow the official documentation for complete data removal.

## 12. Official Resources

- [Hermes Agent — Official GitHub](https://github.com/NousResearch/hermes-agent)
- [Hermes Agent — Official Documentation](https://hermes-agent.nousresearch.com/docs)
- [Hermes Agent — Quickstart](https://hermes-agent.nousresearch.com/docs/getting-started/quickstart)
- [Hermes Agent — Installation](https://hermes-agent.nousresearch.com/docs/getting-started/installation)
- [Hermes Agent — Android / Termux](https://hermes-agent.nousresearch.com/docs/getting-started/termux)
- [Hermes Agent — Official Domains and Safety](https://hermes-agent.nousresearch.com/docs/getting-started/official-domains)
- [DeepSeek — Hermes Integration](https://api-docs.deepseek.com/quick_start/agent_integrations/hermes/)
- [DeepSeek Platform](https://platform.deepseek.com/)
- [DeepSeek API Documentation](https://api-docs.deepseek.com/)

## 13. Contributing

Contributions are welcome.

1. Fork this repository.
2. Create a branch for your changes.
3. Make focused documentation improvements.
4. Verify commands and links against official documentation.
5. Check spelling and Markdown formatting.
6. Open a pull request describing your changes.

Please do not submit unverified installation commands or secrets.

## 14. License

This guide is provided under the MIT License. See [LICENSE](LICENSE).

Hermes Agent and DeepSeek are separate projects. Their names and trademarks belong to their respective owners. This repository is an independent community guide and is not endorsed by either project.
