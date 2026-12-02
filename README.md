# ProtocolProbe registry changes

What changed in the official [MCP Registry](https://registry.modelcontextprotocol.io) list, one file per day. Each day compares two pulls of the registry's public list: the pull of that day and the pull before it.

- **new**: a server name that was not in the earlier pull.
- **newVersion**: a listed server whose latest version changed (from and to are given).
- **removed**: a server name that is no longer in the list.
- **returned**: a server name that is listed again after it had been removed.
- **statusChanged**: the same listed version, but the registry's status or dates differ from the record we held. The publisher's own status message is not copied here (it is the publisher's text; the website quotes it). An entry with no status and no dates means only that message changed.

The registry gives no reason for any change and we give none. This is a record of what the list showed, not an assessment of any server. No server's tools were called, and there is no grade, score or rating here.

The same days are on the website, [protocolprobe.com/mcp/changes](https://protocolprobe.com/mcp/changes), and in its API (`https://protocolprobe.com/api/v1/changes?day=YYYY-MM-DD`, JSON, CSV or NDJSON, [documentation](https://protocolprobe.com/docs/api)). The files in this repository are made by the same code as the API's answer for that day, except that the publisher's status messages are left out.

## Files

| Path | What it is |
|---|---|
| `data/YYYY/MM/YYYY-MM-DD.json` | one day with its name lists |
| `data/YYYY/MM/YYYY-MM-DD.csv` | the same lists, one row per name |
| `data/index.csv` | one row per day, newest first (counts and the number of servers in the list) |
| `data/latest.json` | a copy of the newest day |

**JSON keys:** `date` (the day of the pull), `previousSnapshot` (the day of the pull it is compared with), `snapshotAt`, `source`, `totals.servers` (servers in the list that day), `counts`, `loadedAt` (when our daily run wrote the day), `page`, `dayPage`, `api` (links), and the lists `new`, `newVersion`, `removed`, `returned`, `statusChanged` (name, and the status and date pairs that changed). `counts.statusChanged` and `statusChanged` are absent for days before 2026-10-29, when this check was not recorded; absent means not recorded, never zero.

**CSV columns of a day:** `kind`, `name`, `from`, `to`, `message_from`, `message_to`, `updated_from`, `updated_to`. For `newVersion`, `from` and `to` are the versions; for `statusChanged` they are the registry status; the date columns are filled only on a `statusChanged` row. The two `message_` columns are kept so the columns equal the API's CSV; they are always empty here.

**Index columns:** `date`, `previous_snapshot`, `snapshot_at`, `source`, `servers`, `new`, `new_version`, `removed`, `returned`, `loaded_at`, `page`, `status_changed`.

## Updates

One commit per day, made by our daily run on our own computer after it has loaded the day, so a day appears some hours after its pull. The commit message names the day. If a run fails, that day is missing until the next successful run; nothing is made up. If our record of an older day changes, its files are updated in a commit that says "Update". The first day here is 2026-10-23.

This repository is generated. Please do not open pull requests: the next run would overwrite them. To report a wrong fact, write to hello@protocolprobe.com or see [protocolprobe.com/corrections](https://protocolprobe.com/corrections).

## Licence and citation

The data is licensed [CC BY 4.0](LICENSE). Credit "ProtocolProbe (protocolprobe.com)", link to the licence, and say if you changed it. Names and status messages come from the official MCP Registry. `CITATION.cff` has the citation (GitHub shows it under "Cite this repository"). The full catalogue snapshots are on Zenodo: [10.5281/zenodo.23386799](https://doi.org/10.5281/zenodo.23386799) (all versions).

ProtocolProbe is an independent project. It is not part of the Model Context Protocol project.
