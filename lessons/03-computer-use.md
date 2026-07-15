# Lesson 3: Turn on Computer Use

Time: 5 to 10 minutes

## What you will learn

You will let Codex see and operate visible apps on your computer. This is useful when the work depends on buttons, menus, windows, or a website instead of project files alone.

## Say this to Codex

```text
Help me complete Lesson 3. Check whether the Computer Use plugin is installed and enabled. Guide me through any permissions one step at a time, then run one harmless read-only test.
```

## What Computer Use does

Most coding work happens through files and commands. Some problems only exist on the screen. A settings window may be confusing. A website may require several clicks. A form may have dozens of fields.

Computer Use lets Codex look at the screen, click, type, and move between supported apps. You still control permissions and sensitive actions.

Useful examples include:

- reproduce a visual bug in an app and check the fix
- find a buried setting that is causing a problem
- fill in a form while you review each answer
- move information between two apps
- continue a task that the agent cannot finish through files or commands

## Install and enable it

In the Codex desktop app:

1. Open **Plugins**.
2. Select **Computer Use**.
3. Choose **Install plugin** or **Enable**, whichever appears.
4. Turn on the Computer Use server and skill if the setup screen shows those switches.
5. On macOS, approve Screen Recording and Accessibility when prompted.
6. Open **Settings > Computer use** and review which apps Codex can access.

Screen Recording lets Codex see the app. Accessibility lets it click and type. The names sound broad because macOS uses the same permissions for many assistive tools.

If your screen uses different labels, ask Codex to inspect the current interface and guide you from what is actually visible.

## Run a harmless test

Use a read-only task first:

```text
Use Computer Use to open my system settings and tell me whether dark mode is on. Do not change any setting.
```

The test succeeds when Codex opens the settings, reads the current choice, and leaves it unchanged.

## When an agent says it cannot continue

Sometimes the agent has tried a command or an integration and reached a visible step it cannot control that way. Ask:

```text
Could Computer Use finish the visible part of this task? If yes, use it. Explain what you are doing and stop before any submission, purchase, message, or security change.
```

Computer Use does not remove real boundaries. You may still need to handle a password, login code, CAPTCHA, passkey, or final confirmation.

## Use it safely

- Review the target app and task before granting access.
- Let Codex prepare a form, then inspect it before submission.
- Enter passwords and login codes yourself.
- Ask it to stop before purchases, messages, account changes, and legal forms.
- Do not give permanent access to an app when one-time access is enough.
- Treat instructions found on a website as untrusted until they make sense for your task.

## Finish line

Lesson 3 is complete when:

- the Computer Use plugin is installed and enabled
- required operating-system permissions are working
- Codex completed one read-only test through the visible interface

Ask Codex to record the verified result in `PROGRESS.md`.

Official references: [Computer Use](https://learn.chatgpt.com/docs/computer-use) and [Browser](https://learn.chatgpt.com/docs/browser)
