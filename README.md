# all-monster-issues

Public **issue tracker** for the epg.monster product family. Issues only — no website source.

| Product | Kind | Code | Issues | Project board |
|---------|------|------|--------|----------------|
| **epg.monster** (website / members / API) | **Private project** | **Private** | **Public** (this repo) | [epg.monster](https://github.com/users/gratefulnuckle/projects/1) |
| **epg.monster Studio** (desktop client) | **Open project** | **Open** | **Public** (this repo) | [epg.monster studio](https://github.com/users/gratefulnuckle/projects/2) |

## Privacy (public board)

This repo is a **summary board**, not a full crash dump mirror.

| On GitHub (public) | Private (admin / MariaDB / `issues.md`) |
|--------------------|------------------------------------------|
| Internal ID (`ISS-…`) | Full report body |
| Product / source / severity labels | Member **username**, email |
| Short title + truncated summary | Full stack traces / `issue.json` payload |
| Reporter: **API submission** (never a username) | Feed slugs, local paths, diagnostics |

Secrets, emails, IPs, OS home paths, and access keys are scrubbed before publish.

## How reports land here

```
Studio crash / members form / admin desk
        →  epg.monster API
        →  MariaDB (private detail)
        →  scrubbed short GitHub Issue (this repo)
        →  Project board (website vs studio)
```

Clients never write to GitHub directly.

## Labels

- `product:website` · `product:studio`
- `source:member` · `source:studio` · `source:admin` · `source:llm`
- `severity:minor` · `severity:major` · `severity:critical`

## Links

- Site: https://epg.monster  
- Members: https://my.epg.monster  
- Projects: https://github.com/users/gratefulnuckle?tab=projects  
