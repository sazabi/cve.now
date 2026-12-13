# cve.now

**A free, public vulnerability feed.** [cve.now](https://cve.now) merges the CVE List, the GitHub Advisory Database, OSV, NVD, ENISA's European Vulnerability Database (EUVD), CISA's Known Exploited Vulnerabilities catalog (KEV), FIRST EPSS scores and Exploit-DB into one deduplicated entry per vulnerability, and publishes it as RSS, Atom, JSON Feed, a JSON API and an MCP server. Public reads need no account or API key. A free API key raises request limits; [plans and pricing](https://cve.now/pricing) covers paid access.

This repository is cve.now's home on GitHub: what it is, how to use it, and where to report problems. The service is built and run by [Sazabi](https://www.sazabi.com/?utm_source=cve-now&utm_medium=github&utm_content=readme-intro); its source code is not public.

## Feeds

One endpoint, `https://cve.now/feed`. RSS by default; add `format=atom` or `format=json`. A filter narrows the record types it applies to; [llms.txt](https://cve.now/llms.txt) lists every filter and the types each applies to.

| Feed                                                                                                | URL                                                            |
| --------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Critical: in CISA KEV, CVSS 9+ in a listed technology, or CVSS 7+ with an EPSS score of 0.1 or more | `https://cve.now/feed?filter=critical`                         |
| New CISA Known Exploited Vulnerabilities                                                            | `https://cve.now/feed?filter=kev`                              |
| A public exploit is known                                                                           | `https://cve.now/feed?filter=exploit`                          |
| The newest matches of a search                                                                      | `https://cve.now/feed?q=lodash`                                |
| Default feed                                                                                         | `https://cve.now/feed`                                         |
| One technology                                                                                      | `https://cve.now/feed?tech=nextjs`                             |
| One package ecosystem                                                                               | `https://cve.now/feed?ecosystem=npm`                           |
| Combined                                                                                            | `https://cve.now/feed?filter=critical&tech=nextjs&format=json` |
| Several values                                                                                      | `https://cve.now/feed?tech=nextjs,react&ecosystem=npm,pypi`    |

`filter`, `tech` and `ecosystem` each take one value or several, as a comma list or repeated. An entry must match any listed value of a field and every field given. A feed combines at most 16 combinations of values (for example 4 technologies x 4 ecosystems). The MCP operation `feed.read` takes the same fields, and answers the same JSON as `format=json`.

Ecosystems: `npm`, `pypi`, `go`, `maven`, `crates.io`, `packagist`, `rubygems`, `hex`, `nuget`.

Use [the technology directory](https://cve.now/tech) for current technology slugs. Missing one? [Request it](https://github.com/sazabi/cve.now/issues/new?template=technology-request.yml).

In Slack, run `/feed subscribe https://cve.now/feed?filter=critical` in any channel.

## Check your stack

Upload a lockfile at [cve.now](https://cve.now) to get a shareable report and an RSS feed of only the entries that affect your exact package versions. Supported: `package-lock.json`, `bun.lock`, `pnpm-lock.yaml`, `yarn.lock`, `requirements.txt`, `poetry.lock`, `uv.lock`, `Cargo.lock`, `go.sum`, `Gemfile.lock`, `mix.lock`, `composer.lock`, `Pipfile.lock`, `packages.lock.json` (NuGet), `gradle.lockfile`, `flake.lock` (checked by the git commit each input pins, through OSV; nixpkgs package CVEs are not checked).

For a short package list, build the feed URL yourself:

```
https://cve.now/stack?p=npm:lodash@4.17.20,pypi:django@4.2.0
```

## Check pull requests

The cve.now GitHub App adds a check named `cve.now` to each pull request on the repositories you choose. It fails when the pull request adds a dependency with a known high or critical vulnerability, or one on the CISA KEV list, in a package your code ships. It checks only what the pull request adds, so vulnerabilities already on your target branch never fail it. It is free and needs no workflow file or token.

Sign in at [cve.now/sign-in](https://cve.now/sign-in), open a project, connect GitHub and add the repository. [cve.now/pr-check](https://cve.now/pr-check) has the steps, what the App can see, how to ignore a finding and how to make the check required.

## MCP server

A remote Streamable HTTP MCP server at `https://mcp.cve.now/mcp`. Public operations work anonymously; see [API keys](https://cve.now/agents#keys) for higher limits and [MCP setup](https://cve.now/mcp/setup) for client instructions. Two tools that never change: `search` finds an operation and `execute` runs it. Operations: `entities.search`, `entities.get`, `entities.list`, `feed.read`, `rankings.list`, `rankings.get`, `feedback.send`, `stack.check` and `views.list`. `entities.get` reads one entity of any type (a CVE, an advisory, an early warning, a vendor, a package) by id, and `entities.list` lists a type with its own filters. `entities.search` takes a query (`q`) and structured parameters (`severity`, `kev`, `exploited`, `tech`, `ecosystem`, `vendor`, `package`, `published`, `type`), says why each result matched, and suggests broader queries when nothing matches. `rankings.get` with id `cves` is the cve.now Index. The per-type operations (`cve.get`, `cve.list` and the rest) and `leaderboard.get` still run but are no longer listed; the old tools (`get_vulnerability`, `list_feed`, `check_stack` and the rest) are deprecated since 2026-11-11 and still answer.

**Claude Code**

```sh
claude mcp add --transport http cve-now https://mcp.cve.now/mcp
```

**Codex**

```sh
codex mcp add cve-now --url https://mcp.cve.now/mcp
```

**OpenCode** (`opencode.json`)

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "cve-now": {
      "type": "remote",
      "url": "https://mcp.cve.now/mcp",
      "enabled": true
    }
  }
}
```

**Cursor** (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "cve-now": { "url": "https://mcp.cve.now/mcp" }
  }
}
```

Then ask your agent to run the `stack.check` operation on your project's lockfile.

The [`plugin/`](plugin) folder packages the same server as a plugin for Cursor and ChatGPT.

To have your agent check dependencies on its own, add this to your project's `AGENTS.md` or `CLAUDE.md`:

```md
## Dependency vulnerabilities

Use the cve.now MCP server (https://mcp.cve.now/mcp, no API key) for vulnerability checks:

- Before adding or upgrading a dependency, and when asked whether this project is affected by a CVE, run the `stack.check` operation with the lockfile's contents (or the packages and exact versions).
- For any CVE, GHSA or OSV id, run `entities.get` to see whether it is in CISA KEV, whether its EPSS score has reached 10% (and when), and the fixed versions.
- No matches means cve.now found none, not that the packages are safe.
```

## API

| Endpoint                                | Returns                                                                                                      |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `https://cve.now/<id>`                  | Page for a CVE, GHSA or OSV id                                                                               |
| `https://cve.now/api/v1/entries/<id>`   | The same entry as JSON                                                                                       |
| `https://cve.now/api/v1/<type>`         | One page of a type (`cves`, `advisories`, `early-warnings`, `vendors`, ...) with its filters and `sort`      |
| `https://cve.now/api/v1/entries?since=` | What changed since a time, for polling; `ids=` follows a watchlist                                           |
| `https://cve.now/api/v1/search`         | Search by `q` and the `entities.search` parameters, with match reasons; facet counts only with `facets=true` |
| `https://cve.now/api/v1/rankings/<id>`  | A ranking's rows; `https://cve.now/api/v1/rankings` lists them (`cves` is the cve.now Index)                 |
| `https://cve.now/api/v1/views`          | The saved views (KEV, EPSS, critical, exploits) and the list route each one reads                            |
| `https://cve.now/api/v1/check`          | `POST` exact package versions, a lockfile, or an uploaded `stack_id`                                         |
| `https://cve.now/api/v1/status`         | Source polling health and catalog coverage                                                                   |
| `https://cve.now/openapi.json`          | OpenAPI 3.1 for every route, with its parameters, answers and error codes                                    |
| `https://cve.now/agents`                | The developer guide: REST, MCP, feeds, errors, limits and polling                                            |
| `https://cve.now/llms.txt`              | A plain-text guide for LLMs and agents                                                                       |

Every refusal is JSON with a stable `code`; [/agents#errors](https://cve.now/agents#errors) lists them.

`/feed` and `/api/v1/*` send `Access-Control-Allow-Origin: *`.

Anonymous limits are per IP address; API-key limits are per organization. Create a free key in [Settings](https://cve.now/settings). See the [current limits](https://cve.now/agents#limits) and [API changelog](https://cve.now/changelog).

## Issues

[Open an issue](https://github.com/sazabi/cve.now/issues/new/choose) to report:

- a wrong or missing entry
- two entries that should be merged, or one that merged things it shouldn't
- a technology or package ecosystem you want covered
- a disclosure source we should watch
- a bug in a feed, page, the API or the MCP server

For an error in an upstream record (for example a wrong CVE description), we'll point you to the CNA or advisory database that owns it.

**Don't post unpatched vulnerabilities here.** Issues are public. Report a vulnerability in someone else's product to its vendor. Report a vulnerability in cve.now itself to [security@sazabi.ai](mailto:security@sazabi.ai) (see [SECURITY.md](SECURITY.md)).

This repository doesn't accept pull requests: its files are synced from Sazabi's private monorepo, so a direct change would be overwritten. Open an issue instead.

## OpenAPI

The [OpenAPI 3.1 specification](openapi/openapi.json) mirrors the [production specification](https://cve.now/openapi.json). Use the live URL for the current contract or pin this file to a Git commit for reproducible client generation. The `info.version` is derived from the specification contents: it changes when the published contract changes, not on every deploy. Use the file's Git history to review changes.

Report API and specification problems in [GitHub Issues](https://github.com/sazabi/cve.now/issues/new/choose). The specification is licensed under [Apache 2.0](LICENSE); that does not change the [licensing or commercial terms for the data](https://cve.now/commercial).

## Sources and licensing

Data: the [CVE List](https://www.cve.org), the [GitHub Advisory Database](https://github.com/advisories), [OSV](https://osv.dev), the [NVD](https://nvd.nist.gov), [ENISA EUVD](https://euvd.enisa.europa.eu), the [CISA KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), [FIRST EPSS](https://www.first.org/epss/) and [Exploit-DB](https://www.exploit-db.com). Each entry links to its sources.

cve.now-created content first published on or after December 11, 2026 is licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Earlier content stays under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Upstream data keeps its own license. Personal, research, non-commercial, and internal security team use are free with credit. Using cve.now content in a product or service you sell, reselling it, or redistributing it commercially requires a paid plan and agreement, unless an existing license already gives you those rights. See [Commercial Terms](https://cve.now/commercial) and [plans and pricing](https://cve.now/pricing).

This product uses data from the NVD API but is not endorsed or certified by the NVD.

The documentation, plugin files, and OpenAPI specification in this repository are licensed under [Apache 2.0](LICENSE).

---

Want to know which of these affect your systems? [Sazabi can tell you](https://www.sazabi.com/?utm_source=cve-now&utm_medium=github&utm_content=readme-footer).
