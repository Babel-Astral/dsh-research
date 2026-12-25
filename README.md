# dsh-research

[中文](README.zh.md) | English

Look up the community before you act, instead of reinventing it in the dark.

- **Top-right button**: opens a list of reference sites to maintain (GitHub / Bilibili / Tieba / Zhihu / CSDN / Stack Overflow — add, remove, enable/disable, reorder)
- **Lookup animation**: when the assistant actually goes looking, the button expands into a small window — a wireframe globe with a light dot flying from one site to the next
- **Gate**: before editing a file / running a command / writing code, if there has been no lookup in the last 15 minutes, the tool call is refused once, and the refusal explains how to search with `site:github.com xxx`
- **Anti-loop**: the same agent is blocked at most 2 times, the 3rd goes through; the block quota resets after a lookup

## Data

- Site list: `~/.dsh/research/sites.json` (atomic write; on corruption it falls back to defaults without overwriting the file)
- Log: `~/.dsh/research/log.jsonl`

## Endpoints (local)

| Endpoint | Method | Description |
|---|---|---|
| `/api/research/config.json` | GET | read the site list |
| `/api/research/config.json` | POST | save the site list (body <= 64 KB) |
| `/api/research/ping.json` | GET | counter + last lookup time (front end polls every 1.4 s) |
| `/api/research/reset.json` | GET | restore default sites |

Dual write path: `/api/research/*` and `/research/*`.

## Boundaries

- Pure plugin: no spawn, no ports, no network access, no Python/CLI dependency
- Only accepts local requests (127.0.0.1 / ::1)
- Any exception inside the gate is fail-open - it never takes the host down
- Master switch: `enabled: false` in `cordis.patch.yml`

## Uninstall / rollback

Remove the `link:` dependency from the profile's `package.json` and the row in `dsh.profile.bundles`,
then delete the `node_modules\\dsh-research` junction and restart DSH.

## License

MIT
