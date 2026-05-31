# Skills Library

Reusable runbooks extracted from real engineering sessions.
Each `.md` file is a self-contained skill — a prompt + procedure + code templates.

## How to use with Claude Code

Copy any skill file into `~/.claude/commands/` to activate it as a slash command:

```bash
cp skills/wordpress/wp-disable-comments.md ~/.claude/commands/wp-disable-comments.md
# Now usable as /wp-disable-comments in any Claude Code session
```

Or symlink the entire folder to get all skills at once:

```bash
ln -s ~/skills/wordpress ~/.claude/commands/wordpress
ln -s ~/skills/deployment ~/.claude/commands/deployment
ln -s ~/skills/css ~/.claude/commands/css
ln -s ~/skills/cdn ~/.claude/commands/cdn
```

## How to use with other agentic systems

Each file follows the same structure and works as a prompt injection:
- **OpenAI Assistants / GPTs**: paste file content as a system instruction
- **LangChain / CrewAI**: use file content as a tool description or agent instruction
- **Cursor rules**: copy into `.cursorrules` or a rule block
- **Any MCP client**: serve the files as tool descriptions

## Skill Index

### Deployment
- `deployment/wp-ftp-multisite-deploy.md` — FTP deploy to multiple WP sites via GitHub Actions
- `deployment/github-actions-retrigger.md` — Retry failed GitHub Actions runs

### WordPress
- `wordpress/wp-opcache-bypass.md` — Inject CSS/PHP via mu-plugin to bypass OPcache
- `wordpress/wp-disable-comments.md` — Disable comments site-wide without touching functions.php
- `wordpress/wp-unregister-widgets.md` — Remove default WP widgets from admin
- `wordpress/wp-force-custom-sidebar.md` — Always render theme sidebar ignoring WP admin widget settings
- `wordpress/wp-dynamic-css-version.md` — Fix CSS cache-busting with dynamic version from style.css header

### CDN & Caching
- `cdn/cdn-diagnosis.md` — Identify which CDN is in front and diagnose caching problems
- `cdn/cloudflare-vs-hostinger-cache.md` — Distinguish Cloudflare vs Hostinger HCDN and how to purge each

### CSS & Layout
- `css/css-specificity-debug.md` — Find and fix CSS rule ordering / specificity conflicts
- `css/full-bleed-alignment.md` — Align full-bleed section content with page .wrap grid
- `css/article-layout-alignment.md` — Left-align article heading and body in CSS grid layout
- `css/verify-deploy-across-sites.md` — Curl loop to verify deployed CSS version on N domains
