# completenoobs.com Wiki Roadmap

*A reference document — written so future-you remembers the path we reasoned through.*

-----

## The Problem With MediaWiki

MediaWiki was the starting point. The appeal was familiar: pages in a database, linked to each other, with a working XML export at `xml.completenoobs.com` that any MediaWiki install worldwide can import. That infrastructure is real and worth preserving.

But the problems are also real:

- Massive, constantly changing codebase
- PHP + database dependency — can’t host statically or on IPFS
- Spam and vandalism constant management burden
- Hard to fork, hard to contribute cleanly
- Rebase/fork path is painful long-term maintenance

-----

## The Decision: VitePress + Git

After exploring options, the path forward is **VitePress** (MIT licensed) with **GitHub** for hosting the source, moving to **GitLab** when Hive-gated editing is ready.

### Why VitePress

- Node.js based — same ecosystem as v4call
- MIT licence — use, modify, ship, no restrictions
- Markdown files are the database — no PHP, no SQL
- Outputs pure static HTML — hostable anywhere, including IPFS
- Supports raw HTML inside Markdown — so `<audio>`, `<video>`, `<iframe>` all work natively
- Vue components can be embedded in pages — path to custom Hive media players inside wiki pages
- `<details>` / `<summary>` HTML tags work inside Markdown — replaces MediaWiki expandable infoboxes cleanly

### Markdown replaces Wikitext

Full MediaWiki wikitext parsing in JS is a years-long project (see: Parsoid). Markdown gives 95% of the utility with mature, stable tooling. For collapsible infobox-style content, the HTML `<details>` tag works natively in browsers with zero JS required:

```markdown
<details>
<summary>▶ Extra info</summary>

More content in here, supports **markdown** formatting.

</details>
```

-----

## What You Gain Over MediaWiki

|Feature                       |MediaWiki          |VitePress + Git                     |
|------------------------------|-------------------|------------------------------------|
|Spam / vandalism control      |Constant problem   |Nothing merges without your approval|
|See exact diff of contribution|Clunky             |Native git diff                     |
|Review before publishing      |Complex permissions|PR workflow                         |
|Fork and run own copy         |Painful            |One git clone                       |
|IPFS hosting                  |Very painful       |Natural — build once, pin CID       |
|Codebase to maintain          |Huge               |Minimal                             |
|Browser editor (edit on fly)  |Built in           |Needs TinaCMS (see below)           |
|One-click XML import/export   |Native             |Not built in — see migration section|

-----

## What You Lose (And How To Handle It)

### XML Import/Export Compatibility

MediaWiki’s XML export at `xml.completenoobs.com` is genuine infrastructure — any MediaWiki install worldwide can import it. VitePress has no equivalent.

**Mitigation options:**

1. Keep MediaWiki running as the canonical editor. Run a nightly job that exports content and builds VitePress output from it (`pandoc` converts MediaWiki XML to Markdown). Best of both worlds during transition.
1. Accept that git clone replaces XML import. `git clone https://github.com/completenoobs/wiki` gives anyone the full wiki instantly, with complete history. Different mental model, same capability.

**Recommended:** Keep `xml.completenoobs.com` alive during transition. Don’t burn that bridge until VitePress is fully working.

-----

## Phase 1: GitHub Basics (Start Here)

Get the fundamentals working before anything fancy.

### Setup

```bash
npm install -g vitepress
mkdir completenoobs-wiki && cd completenoobs-wiki
vitepress init
npm run dev
# Opens at http://localhost:5173
```

### Local network sharing

```bash
vitepress dev --host 0.0.0.0
# Anyone on local network hits your IP and sees the wiki live
```

### Deployment via GitHub Actions

Create `.github/workflows/deploy.yml`:

```yaml
on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm install && npm run build
      - run: # deploy /dist to your hosting or IPFS pin
```

Every merge to main triggers automatic rebuild and redeploy. Zero manual work after setup.

### Contributor workflow

1. Anyone forks `completenoobs/wiki` on GitHub
1. Edits Markdown in GitHub’s browser editor (no git knowledge needed)
1. Submits a pull request
1. You review the exact diff — line by line
1. Approve and merge → site rebuilds automatically

### Browser editor (edit on the fly)

VitePress has no built-in browser editor. Add **TinaCMS** for a MediaWiki-like “click edit on page” experience. TinaCMS adds an `/admin` panel, saves edits back to git automatically, and has its own login layer separate from GitHub access.

-----

## Phase 2: Media Support

Standard HTML works inside Markdown in VitePress — no plugins needed:

```markdown
<!-- Image -->
![alt text](./image.jpg)

<!-- Audio -->
<audio controls src="./track.mp3"></audio>

<!-- Video -->
<video controls src="./clip.mp4"></video>

<!-- PDF -->
<iframe src="./doc.pdf" width="100%" height="600px"></iframe>
```

### IPFS media via custom Vue component

Since VitePress supports Vue components inside Markdown, you can build a `<HiveMediaPlayer>` component that fetches from your IPFS gateway, decrypts if needed, and plays — all inside a wiki page:

```markdown
## Listen to this

<HiveMediaPlayer cid="Qm..." type="mp3" />
```

This is a natural extension of v4call’s existing IPFS media handling code. **Don’t build this in Phase 1 — it’s a later enhancement.**

-----

## Phase 3: GitLab + Hive-Gated Editing

*This is the interesting novel piece. Do this after Phase 1 and 2 are solid.*

### Why GitLab over GitHub for this

GitLab’s API and self-hosting options give more control over authentication flow. GitHub does not support custom authentication providers in the same way.

### VitePress on GitLab — works fine

```yaml
# .gitlab-ci.yml
pages:
  image: node:18
  script:
    - npm install
    - npm run build
    - mv docs/.vitepress/dist public
  artifacts:
    paths:
      - public
  only:
    - main
```

GitLab Pages hosts the output. Identical to GitHub Actions deployment.

### Hive-gated edit access — the architecture

```
User opens Hive Keychain
        ↓
Signs a challenge message
        ↓
Your auth server verifies signature against Hive blockchain
        ↓
Checks conditions (HP, account age, token holding, reputation, etc.)
        ↓
If pass: server issues a scoped GitLab token OR commits on user's behalf
        ↓
User can now edit wiki content
```

**Option A — Direct GitLab token grant:**
Auth server makes GitLab API call to grant repository access. User gets edit rights scoped to their Hive account. Simpler but exposes GitLab tokens.

**Option B — TinaCMS + Hive auth (recommended):**
TinaCMS handles the browser editor. Replace TinaCMS login with Hive Keychain authentication. Your backend only allows CMS saves if Hive conditions pass. GitLab token stays server-side — user never sees it. Your server commits on their behalf.

### Conditions you can gate on

Since you’re querying Hive blockchain during auth, you can check anything:

- Minimum HP (Hive Power)
- Account age
- Specific token holding or staking (directly relevant to v4call tokenomics)
- Reputation score
- NFT ownership

### Effort estimate

Meaningful but not enormous — a few weeks of focused work. The Hive signature verification patterns already exist in v4call. The GitLab API integration is well documented. The novel part is wiring them together.

**This does not exist yet as a ready-made tool.** It would be genuinely novel completenoobs infrastructure and potentially useful to the broader Hive ecosystem.

-----

## Migration From MediaWiki

When ready to migrate existing content:

```bash
# pandoc converts MediaWiki XML export to Markdown
pandoc -f mediawiki -t markdown input.wiki -o output.md
```

Bulk conversion scripts exist. Tables and templates need manual cleanup but prose converts cleanly.

-----

## Summary: The Path

```
NOW:        Keep MediaWiki running, preserve xml.completenoobs.com

PHASE 1:    VitePress + GitHub
            - Get wiki building and deploying
            - Contributor PR workflow working
            - TinaCMS for browser editing
            - xml.completenoobs.com still live in parallel

PHASE 2:    Media support
            - Audio, video, PDF in wiki pages
            - IPFS gateway integration
            - Custom Vue media components (later)

PHASE 3:    Migrate to GitLab
            - Hive Keychain authentication layer
            - Condition-gated edit access
            - Decommission MediaWiki when confident
```

-----

*Document produced: May 2026. Main quest at time of writing: v4call federation reliability via Nostr gossip architecture. Do not start this wiki quest until federation is working.*