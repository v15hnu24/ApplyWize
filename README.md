<p align="center">
  <img src="assets/icon.png" width="96" height="96" alt="ApplyWize">
</p>

<h1 align="center">ApplyWize skill</h1>

<p align="center">
  Find fresh jobs, tailor your resume to each one, and get every application
  ready to submit, from inside Claude, ChatGPT, Cursor or any AI app that
  supports MCP.
</p>

<p align="center">
  <a href="https://applywize.co">Website</a> ·
  <a href="#install">Install</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#credits-and-limits">Credits</a> ·
  <a href="SECURITY.md">Security</a>
</p>

---

> **Status, December 2026:** the connector at `mcp.applywize.co` is opening
> soon. Until it is live, the skill takes you through the same steps on
> [applywize.co](https://applywize.co). Watch this repository to hear when
> it opens.

## What it does

Applying for one job is three jobs: finding a role that is still open,
rewriting your resume for it, and typing your whole history into another
form. This skill lets your AI assistant do the first two with your
ApplyWize account, and gets the third ready for you to check.

You say:

> Find backend jobs in Bengaluru posted this week, tailor my resume to the
> best three, and get them ready to apply.

Your assistant:

1. Connects to ApplyWize and signs you in with Google (first time only).
2. Shows your credits and how many jobs you can pull today.
3. Pulls fresh jobs and shows them in a table.
4. Tells you what tailoring costs and waits for your yes.
5. Tailors your resume to each job, and shows what changed.
6. Gives you a download link for each resume.
7. Opens each job post. The ApplyWize extension fills the form with the
   tailored resume. **You check it and click Submit.**
8. Marks each one applied, so you can track it.

## Install

Pick the app you use. Each one takes about a minute.

### Claude Code

```text
/plugin marketplace add v15hnu24/ApplyWize
/plugin install applywize@applywize
```

The plugin adds the skill and the ApplyWize connector together. Restart
Claude Code, type `/mcp`, pick `applywize` and sign in with Google.

### Claude (web, desktop and mobile)

1. **Add the connector.** Settings → Connectors → Add custom connector.
   Name `ApplyWize`, URL `https://mcp.applywize.co/mcp`. Choose Connect and
   Continue with Google.
2. **Add the skill.** Download `applywize-skill.zip` from
   [Releases](https://github.com/v15hnu24/ApplyWize/releases), then
   Settings → Capabilities → Skills → Upload skill.
3. Start a chat and say "find me jobs with ApplyWize".

### ChatGPT

1. Settings → Apps & Connectors → Advanced settings → turn on Developer
   mode.
2. Apps & Connectors → Create. Name `ApplyWize`, URL
   `https://mcp.applywize.co/mcp`, authentication OAuth. Sign in with
   Google.
3. Make a Project and paste [`chatgpt/INSTRUCTIONS.md`](chatgpt/INSTRUCTIONS.md)
   into its instructions.

### Cursor, VS Code, Codex and other MCP apps

Add a remote MCP server at `https://mcp.applywize.co/mcp` and sign in when
asked. Exact steps for each app are in
[`skills/applywize/references/setup.md`](skills/applywize/references/setup.md).
Agents that read `AGENTS.md` pick up the skill from this repository on
their own.

### The browser extension

The last step uses the free ApplyWize extension to fill job forms:
[Chrome Web Store](https://chromewebstore.google.com/detail/odialcgfdnehelcapbefjfegpfdhkneh).
It works in Chrome, Edge, Brave and Arc. Sign in with the same Google
account. The skill reminds you when you need it.

## How it works

```mermaid
flowchart LR
  U([You]) --> A[Your AI app<br/>with this skill]
  A -- MCP, OAuth --> S[ApplyWize<br/>mcp.applywize.co]
  S --> J[(Fresh job index)]
  S --> T[Resume tailoring]
  S --> W[Your credits]
  A -- job link --> B[Job post in your browser]
  E[ApplyWize extension] -- fills the form --> B
  U -- checks and clicks Submit --> B
```

- **The skill** is plain instructions in
  [`skills/applywize/SKILL.md`](skills/applywize/SKILL.md). It tells your
  assistant the order of the steps and the rules it must keep.
- **The connector** is the ApplyWize MCP server. It does everything that
  needs ApplyWize: the job index, tailoring, your credits and your
  applications. Your assistant only sees what the tools return.
- **The extension** fills the form on the job site. You submit.

Your AI app's plan pays for the conversation. ApplyWize credits pay for the
work only ApplyWize can do.

## Credits and limits

| Action | Cost |
|---|---|
| Sign up with Google | Free, with starter credits |
| Check your account | Free |
| Pull jobs, up to your daily amount | Free |
| Pull jobs past your daily amount | Credits, or the Pro plan |
| Tailor a resume to one job | Credits |
| Download a resume, prepare an application, track it | Free |

Your assistant always reads the live prices and limits from ApplyWize and
asks before spending a single credit. When you run out, you can wait for
the daily reset, [invite a friend](https://applywize.co/dashboard/refer) for
free credits, or buy more on [applywize.co](https://applywize.co/dashboard).

There is a daily ceiling on job pulls for every account, paid or free. It
keeps results fresh and stops bulk copying.

## What it will never do

- Ask for your password, a code, or a token in the chat
- Spend credits without your yes
- Add skills, jobs or numbers to your resume that are not true
- Submit an application, sign in to a job site, or solve a CAPTCHA
- Apply to jobs in a loop

Job sites can block accounts that apply automatically, and a careless
application can cost you the job. The last click is always yours.

## Privacy

Sign-in is OAuth on applywize.co. Your AI app gets a token that only works
with the ApplyWize tools, and you can remove it any time from the app's
connector settings. Your resume stays in your ApplyWize account; the skill
tells your assistant not to paste it anywhere else. Full policy:
[applywize.co/privacy](https://applywize.co/privacy).

## What is in this repository

```text
skills/applywize/
  SKILL.md                     the steps your assistant follows
  references/
    setup.md                   connecting in each AI app
    credits.md                 credits, limits, what to do when out
    apply-flow.md              applying with the extension
    tailoring-rules.md         what tailoring may and may not change
.claude-plugin/                Claude Code plugin and marketplace files
.mcp.json                      the connector, added on plugin install
chatgpt/INSTRUCTIONS.md        instructions for a ChatGPT Project
AGENTS.md                      entry point for Codex, Cursor and others
```

The ApplyWize service itself is not open source. This repository is the
open part: the instructions, so you can read exactly what your assistant is
told to do.

## Questions

**Do I need to pay?** No. A free account has starter credits and a daily
amount of job pulls. Pay only if you want more.

**Can it apply to 20 jobs while I sleep?** No, on purpose. It can get 20
applications ready. You check and submit each one, which takes about a
minute.

**Does it work without the connector?** Partly. Without it, the skill sends
you to the same steps on applywize.co.

**Something is wrong.** [Open an issue](https://github.com/v15hnu24/ApplyWize/issues).
For your account or billing, use [support](https://applywize.co/dashboard/help).

## Contributing

Pull requests that make the steps clearer or add setup for another app are
welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## License

[MIT](LICENSE). The ApplyWize name and logo are not covered by the license.
