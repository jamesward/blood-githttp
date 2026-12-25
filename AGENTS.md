This is a Blood workspace: the package `githttp` (at the root, namespace `githttp`), a read-only client for remote git repositories over smart HTTP, protocol version 2, written in pure Blood; and the package `githttp.testing` (`testing/`), a stand-in server for tests. Its GitHub repository is https://github.com/jamesward/blood-githttp. Its first user is [ghskills](https://github.com/jamesward/ghskills).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.

## Skills

Follow the `zen-of-projects` Skill (its "Blood Projects" section); this file records only project facts and exceptions. For the Blood language, follow the `blood` Skill; for design, domain modeling, effects and testing strategy, follow `zen-of-james`. They come from the `skills` MCP server (in `.mcp.json` and `.kiro/settings/mcp.json`), which serves the `blood` Skill at the version of the `toolchain:` pin. Read the relevant ones before working.

## MCP

`skills`, in `.mcp.json` (enabled in `.claude/settings.json`) and `.kiro/settings/mcp.json`. In Claude Code its tools may be deferred: load them with ToolSearch.

## Build and test

```bash
blood pkg fetch && blood check && blood lint && blood test
```

- The tests need `git` (they build repositories and serve them with `git upload-pack`), but no network or Docker.
- `github_tests.blood` reads GitHub only with `GITHTTP_GITHUB=1`; otherwise it passes without running.

## Layout

- `error.blood`: `githttp.Error` (`Missing`, `TooLarge`, `Failed`) and `githttp.Limits`.
- `object_id.blood`: `githttp.ObjectId`, `githttp.ObjectKind`, `githttp.Object` (its id always computed from its data).
- `pkt_line.blood`: pkt-line reading and writing.
- `delta.blood`: `githttp.apply_delta`.
- `pack.blood`: `githttp.parse_pack`, `githttp.Pack`.
- `objects.blood`: commits, trees, `githttp.Path`, `githttp.is_safe_segment`.
- `transport.blood`: the `githttp.Transport` service and `githttp.Transport.Live`.
- `protocol.blood`: `githttp.Repo`, `connect`, `ls_refs`, `fetch` and their parsers.
- `subtree.blood`: `githttp.read_subtree`.
- `testing/server.blood`: `githttp.testing.UploadPack` and the helpers that build test repositories.

## Rules

- Never run `git` or any program in the `githttp` package; only `githttp.testing` does, and it stays a test dependency.
- Everything a server sends is untrusted: check a declared size against `githttp.Limits` before allocating, fail with a typed `githttp.Error`, never trap. Every refusal has a test.
- `read_subtree` receives nothing outside the requested directory but the commit and the trees on the way to it; `remote_tests.blood` checks every object a server sends. Keep its four kinds of round trip (README) and that test.
- A tree entry name that `is_safe_segment` refuses fails the parse; output paths are made only of checked names.
- An error that means "not there" is `Missing`; don't fold it into `Failed`, callers drop cached data on it.
- Test repositories set `commit.gpgsign false` and `tag.gpgsign false`, and `githttp.testing.sh` ignores the user's git configuration (`GIT_CONFIG_GLOBAL=/dev/null`): a test that hangs on `git tag` is a signing prompt.
- Every README code example has a matching test in `readme_tests.blood`.
- Keep `blood lint` free of findings in this workspace.

## Maintenance routine

`.factory/MAINTENANCE.md`, run by a scheduled routine.

## Exceptions

- The `skills` MCP URL names the `blood` Skill at 0.0.21, not the 0.0.23 the toolchain pins: no newer SkillsJar was published when this was set up. Move it to the pinned version once it's published.
- The stand-in server is a second workspace member rather than part of `githttp`, so that consumers of `githttp` don't grant it `.Process`.
