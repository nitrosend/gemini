# Nitrosend for Gemini CLI

<img src="assets/logo.png" alt="Nitrosend mark" width="96" />

Work with your Nitrosend email account from Gemini CLI. The extension connects to Nitrosend's hosted OAuth MCP at `https://api.nitrosend.com/mcp` and includes a guided skill for campaigns, flows, audiences, tests and result readback. It carries the current Nitrosend mark and no credentials or local server.

## Who can use Gemini CLI

Since June 18, 2026, Gemini CLI no longer serves Google AI Pro and Ultra subscribers or the free Gemini Code Assist tier ([Google's announcement](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)). It still works with a paid Gemini API key, a Gemini Enterprise Agent Platform key, or a Gemini Code Assist Standard or Enterprise license.

On a consumer or free Google plan, use one of these instead:

- **Antigravity (app or `agy` CLI):** `agy plugin install https://github.com/nitrosend/claude`, then Customizations > Authenticate. See the [Antigravity guide](https://docs.nitrosend.com/integrations/antigravity).
- **Gemini app (web):** if your plan includes custom apps, go to Settings > Connected Apps > Add a custom app and paste `https://api.nitrosend.com/mcp`. Custom apps need a personal Google account (18+, in the US, in English).

Full walkthrough: [nitrosend.com/integrations/gemini](https://nitrosend.com/integrations/gemini).

## Install in Gemini CLI

```bash
gemini extensions install https://github.com/nitrosend/gemini
```

Gemini CLI loads `gemini-extension.json`, the `GEMINI.md` context and the `nitrosend-email` skill. The server is set up for OAuth with dynamic discovery. Gemini CLI opens a browser sign-in when it first connects to Nitrosend; if it doesn't, or to switch logins, run `/mcp auth nitrosend`. No Nitrosend API key needed. Confirm the selected account and brand before drafting or sending. Live sends and imports should follow the account's consent, sender and readiness checks; a draft or test is not a delivered campaign.

The hosted connector is for Nitrosend account work. The separate [CLI, API and SDK](https://docs.nitrosend.com/) serve terminal and application integrations; this extension does not install them.

[MCP setup](https://docs.nitrosend.com/mcp) · [Privacy](https://nitrosend.com/privacy) · [Terms](https://nitrosend.com/terms) · Contact: `contact@nitrosend.com`

The extension files are [MIT licensed](LICENSE). The Nitrosend service and brand are governed by their own terms.
