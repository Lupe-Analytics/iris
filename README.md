# Iris (beta)

Iris is a small program for your Mac that lets AI agents such as Claude Desktop read **only the Gmail messages and Google Drive files you choose**, read-only. Your Google login stays on your Mac; each agent gets its own key and only the access you grant it, for as long as you say. Every read and every refusal is written to an audit log.

This repository only holds the downloads for beta testers. The source code is not public.

## Install

You need a Mac with macOS 14 or newer. Open **Terminal** (Applications → Utilities) and paste:

    curl -fsSL https://iris.lupeanalytics.com/install.sh | sh

No administrator password is needed. The installer downloads the latest release from this page, checks its checksum, and starts the setup:

- Your browser opens to connect a Google account. Google warns that it has **not verified the app**: choose **Advanced**, then continue to Iris.
- Connecting, adding an agent and granting access ask for **Touch ID** (or your login password).
- Iris is not yet signed by Apple. If macOS says it "cannot be verified", stop and tell us; please don't change your security settings.

To update, run the same line again. After an update, macOS may ask once more whether Iris may use its Keychain entries: run `iris unlock` and choose "Always Allow".

If something is unclear, paste what Terminal shows into Claude and ask, or ask us.

## Good to know

- Content that Iris passes to your agent may be sent to that agent's AI provider. Iris limits what the agent can read; it does not control where the agent sends it.
- Use a test label and a test Drive folder at first if you prefer.

## Report a problem

Open an issue here (a GitHub account is needed) or message us directly. Please include your macOS version, whether your Mac has Apple silicon or Intel, the step that went wrong, and the output of

    iris doctor

It contains no keys, tokens or mail, but read it before you share it.

## Remove Iris

    iris service uninstall
    rm ~/.local/bin/iris

Your data stays in `~/Library/Application Support/Iris`. Keep that folder if you may install Iris again: a fresh setup after deleting it currently fails with "the pinned public key does not belong to the Secure Enclave key" (we're fixing this). Also remove Iris from your Google account under Security → Third-party connections.
