# all-monster-issues

Public **issue tracker** for the epg.monster product family.

| Product | Code | Issues | Project board |
|---------|------|--------|----------------|
| **epg.monster** (website / members / API) | **Private** | **Public** (this repo) | [epg.monster](https://github.com/users/gratefulnuckle/projects/1) |
| **epg.monster Studio** (desktop client) | **Open project** | **Public** (this repo) | [epg.monster studio](https://github.com/users/gratefulnuckle/projects/2) |

## How reports land here

Clients and portals **do not** write to GitHub directly.

```
Studio crash / members form / admin desk
        →  epg.monster API
        →  MariaDB (private detail)
        →  scrubbed GitHub Issue (this repo)
        →  Project board (website vs studio)
```

- Website app source stays **private**.
- Studio remains an **open** project (its code lives in its own public repo when published).
- **This repo has no website code** — issues and project boards only.

## Labels

- `product:website` · `product:studio`
- `source:member` · `source:studio` · `source:admin` · `source:llm`
- `severity:minor` · `severity:major` · `severity:critical`

## Links

- Site: https://epg.monster  
- Members: https://my.epg.monster  
- Studio crash handshake: https://onoj.wtf/handshake-issues  
