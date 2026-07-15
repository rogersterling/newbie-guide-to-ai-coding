# Lesson 4: Put a site on the internet

Time: about 10 minutes after account signup

## What you will learn

You will see the difference between a site that runs only on your computer and one that other people can visit. You will set up Cloudflare and publish the tiny site in `practice-site/public/` using Cloudflare Pages.

Account creation or login may make this lesson longer. You can pause after any section and resume later.

## Say this to Codex

```text
Help me complete Lesson 4 with the practice-site folder. Explain local preview and hosting in plain language. Help me set up Cloudflare and Wrangler, scan the public folder for private information, and ask before making it public.
```

## Localhost and hosting

**Localhost** means a program is serving a site from your own computer. The preview address often starts with `http://localhost`. It is useful for building and testing. Other people usually cannot open that address because the site is running on your machine.

**Hosting** means copying the site to computers that stay connected to the internet. A host gives the site a public address. Cloudflare Pages can provide an address ending in `pages.dev`.

Think of localhost as viewing a poster on your kitchen table. Hosting is putting a copy in a public window where other people can see it.

## Set up Cloudflare

You need a Cloudflare account. The free plan is enough for this small static site.

Let Codex guide you to [dash.cloudflare.com](https://dash.cloudflare.com/). You should create the account, accept any terms, and complete login or verification yourself.

Cloudflare’s command-line tool is named **Wrangler**. A command-line tool is a program Codex can operate by typing commands for you.

Codex should work inside `practice-site/` and:

1. Check that Node.js and npm are available.
2. Run `npm install` to install Wrangler for this practice site.
3. Run `npx wrangler login --use-keyring` to connect the tool to your Cloudflare account using the operating system’s secure credential storage.
4. Pause while you approve the login in your browser.
5. Run `npx wrangler whoami` to confirm the connection without showing private credentials.

You do not need to memorize these commands. Know what each one is proving.

## Preview the site on your computer

Ask Codex to run:

```text
npm run dev
```

Wrangler will print a localhost address. Open it in the built-in browser. Ask Codex to verify that the page displays correctly.

At this point the site is still private to your machine. You can change the words or colors and refresh the preview without publishing anything.

## Check before publishing

Anything inside `practice-site/public/` may become public. Before deployment, Codex must check for:

- passwords, API keys, and login tokens
- `.env` files or other secret configuration
- private names, addresses, documents, or photos
- files that were included by mistake

HTTPS protects information while it travels between a visitor and the site. It does not make the page private.

A password box written only in browser code is decoration, not real protection. Use Cloudflare Access or server-side authentication for anything private. Keep this first site public and harmless.

## Publish with Cloudflare Pages

Once the local preview looks right and the safety check passes, Codex should explain that the next action creates a public URL and ask for your approval.

After you approve, it can run:

```text
npx wrangler pages project create
npm run deploy
```

Cloudflare will ask for a project name and production branch the first time. Use a short project name that contains no personal information. `ai-coding-practice` plus a few memorable letters is a good pattern.

Codex should open the final `pages.dev` address and verify the real public page. A successful command alone is incomplete verification.

## What stays your responsibility

- Decide what can be public.
- Review account, payment, and permission screens.
- Keep secrets out of the project folder.
- Ask for authentication before publishing personal or customer data.
- Tell Codex to remove a public deployment when you no longer want it online.

## Finish line

Lesson 4 is complete when:

- Wrangler is installed for the practice site and connected to your Cloudflare account
- the site works at a localhost address
- the deployment folder has been checked for private information
- you approved publication
- Codex opened and verified the final public `pages.dev` address

Ask Codex to save the public URL and a short, non-sensitive resume note in `PROGRESS.md`.

Official references: [Cloudflare Pages](https://developers.cloudflare.com/pages/), [install Wrangler](https://developers.cloudflare.com/workers/wrangler/install-and-update/), and [Direct Upload](https://developers.cloudflare.com/pages/get-started/direct-upload/)
