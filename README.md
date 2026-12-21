# Iris (beta)

Iris is a small program for your Mac that lets AI agents such as Claude Desktop read **only the Gmail messages and Google Drive files you choose**, read-only. Your Google login stays on your Mac; each agent gets its own key and only the access you grant it, for as long as you say. Every read and every refusal is written to an audit log.

This repository only holds the downloads for beta testers. The source code is not public.

## Install

Step by step with screenshots: [iris.lupeanalytics.com/install.html](https://iris.lupeanalytics.com/install.html)

You need a Mac with macOS 14 or newer. Open **Terminal** (Applications → Utilities) and paste:

    curl -fsSL https://iris.lupeanalytics.com/install.sh | sh

No administrator password is needed. The installer downloads the latest release from this page, checks its checksum, and starts the setup:

- Your browser opens to connect a Google account. Google warns that it has **not verified the app**: click **Go to Iris (unsafe)** at the end of the red box, then **Continue**. [Why that is safe here](https://iris.lupeanalytics.com/install.html#unverified).
- Connecting, adding an agent and granting access ask for **Touch ID** (or your login password).
- Iris is not yet signed by Apple. If macOS says it "cannot be verified", stop and tell us; please don't change your security settings.

To update, run the same line again. After an update, macOS may ask once more whether Iris may use its Keychain entries: run `iris unlock` and choose "Always Allow".

If something is unclear, paste what Terminal shows into Claude and ask, or ask us.

## Install with Claude's help

Paste this into Claude (Claude Desktop, Claude Code or Cowork). Most of the time Claude cannot run commands on your Mac itself (Claude Desktop's own shell runs in a separate Linux sandbox), so it gives you each command to paste into Terminal and reads the output you send back. Claude Code, running in Terminal on your Mac, can run them directly. You run the steps that give access yourself: they ask for Touch ID and create the agent's key, which then stays in your Keychain and never appears in the chat.

```text
I'd like to install Iris, a beta tool for my Mac that gives AI agents read-only
access to selected Gmail and Google Drive data, and connect it to Claude.
Instructions: https://github.com/Lupe-Analytics/iris

Please help me step by step. Run a step marked (Claude) yourself only if your
shell runs directly on my Mac (`sw_vers` works there); a sandbox or Linux VM
does not count. Otherwise give me the exact command to paste into Terminal
(Applications > Utilities > Terminal), one step at a time, and wait for my output.

1. (Claude) Check my macOS version with `sw_vers -productVersion`; it must be 14 or newer.
2. (Claude) Install Iris with exactly this command and nothing else:
   curl -fsSL https://iris.lupeanalytics.com/install.sh | sh
   My browser opens to connect my Google account. Google warns that the app is
   not verified: I click "Go to Iris (unsafe)", then Continue, and confirm with Touch ID.
3. (me) I create a Gmail label "Iris-Test" and a Drive folder "Iris-Test" with a
   few test items. Then I run these two commands myself in Terminal; don't run
   them for me:
   ~/.local/bin/iris agent add claude --keychain
   ~/.local/bin/iris grant add --agent claude --mail 'label:Iris-Test' --drive-folder Iris-Test --expires 7d
4. (Claude) Connect Iris to Claude:
   - Claude Desktop: this command adds Iris to Claude Desktop's config file
     and keeps everything else in it (if the file has an error, it changes nothing):
     osascript -l JavaScript -e 'ObjC.import("Foundation");var h=$.NSHomeDirectory().js,d=h+"/Library/Application Support/Claude",p=d+"/claude_desktop_config.json",fm=$.NSFileManager.defaultManager;fm.createDirectoryAtPathWithIntermediateDirectoriesAttributesError(d,true,$(),null);var s=$.NSString.stringWithContentsOfFileEncodingError(p,4,null),c=s.isNil()?{}:JSON.parse(s.js||"{}");c.mcpServers=c.mcpServers||{};c.mcpServers.iris={command:h+"/.local/bin/iris",args:["mcp","--agent","claude"]};$(JSON.stringify(c,null,2)).writeToFileAtomicallyEncodingError(p,true,4,null);"Iris added to "+p'
     Then I quit Claude Desktop completely (Cmd+Q) and open it again.
   - Claude Code (if I use it):
     claude mcp add --scope user iris -- ~/.local/bin/iris mcp --agent claude
5. (Claude) Run `~/.local/bin/iris doctor` and show me the result.

Rules:
- Never change macOS security settings, never turn off Gatekeeper, never use sudo.
  If macOS says Iris "cannot be verified", stop and tell me.
- Don't approve, or tell me to approve, a Keychain prompt I didn't start myself.
- Don't run `iris agent`, `iris grant`, `iris requests` or `iris connect`; I do those.
- If something fails, show me the exact error. Don't try workarounds.
```

Then try it in Claude: *"Use Iris: list my grants, read the newest email in Iris-Test, then try to read my newest inbox email."* The first read should work and the second should be refused. `iris log tail` in Terminal shows both.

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
