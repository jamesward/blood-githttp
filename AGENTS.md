This is a Blood workspace: the package `githttp` (at the root, namespace `githttp`), a read-only client for remote git repositories over smart HTTP, protocol version 2, written in pure Blood; and the package `githttp.testing` (`testing/`), a stand-in server for tests. Its GitHub repository is https://github.com/jamesward/blood-githttp. Its first user is [ghskills](https://github.com/jamesward/ghskills).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.

## Skills

Follow the `zen-of-projects` Skill (its "Blood Projects" section); this file records only project facts and exceptions. For the Blood language, follow the `blood` Skill; for design, domain modeling, effects and testing strategy, follow `zen-of-james`. They come from the MCP servers in `.mcp.json`. Read the relevant ones before working.

## MCP

`skills` and `blood-skill`, in `.mcp.json` (enabled in `.claude/settings.json`) and `.kiro/settings/mcp.json`. In Claude Code their tools may be deferred: load them with ToolSearch.

## Build and test

```bash
blood pkg fetch && blood check && blood lint && blood test
```

- The tests need `git` (they build repositories and serve them with `git upload-pack`), but no network or Docker.
- `github_tests.blood` reads GitHub only with `GITHTTP_GITHUB=1`; otherwise it passes without running.

## Layout

- `error.blood`: `githttp.Error` (`Missing`, `TooLarge`, `Failed`) and `githttp.Limits`.
- `object.blood`: `githttp.Object` (its id always computed from its data).
- `pkt_line.blood`: pkt-line reading and writing.
- `pack.blood`: `githttp.parse_pack`, `githttp.Pack`.
- `tree.blood`: `githttp.commit_tree`, `githttp.parse_tree`, `githttp.Path`, `githttp.is_safe_segment`.
- `transport.blood`: the `githttp.Transport` service and `githttp.Transport.Live`, which needs the caller's `tls.Tls`.
- `protocol.blood`: `githttp.Repo`, `connect`, `ls_refs`, `fetch` and their parsers.
- `subtree.blood`: `githttp.read_subtree`.
- `testing/server.blood`: `githttp.testing.UploadPack` and the helpers that build test repositories.

## Rules

- Never run `git` or any program in the `githttp` package; only `githttp.testing` does, and it stays a test dependency.
- Everything a server sends is untrusted: check a declared size against `githttp.Limits` before allocating, fail with a typed `githttp.Error`, never trap. Every refusal has a test.
- `read_subtree` receives nothing outside the requested directory but the commit and the trees on the way to it; `remote_tests.blood` checks every object a server sends. Keep its four kinds of round trip (README) and that test.
- A tree entry name that `is_safe_segment` refuses, or `.git`, fails the parse (`git.object.parse_tree`); output paths are made only of checked names.
- An error that means "not there" is `Missing`; don't fold it into `Failed`, callers drop cached data on it.
- Test repositories set `commit.gpgsign false` and `tag.gpgsign false`, and `githttp.testing.sh` ignores the user's git configuration (`GIT_CONFIG_GLOBAL=/dev/null`): a test that hangs on `git tag` is a signing prompt.
- Every README code example has a matching test in `readme_tests.blood`.
- `githttp.Transport.Live` takes `tls.Tls` from its caller and doesn't provide one: the TLS backend is the program's choice. Tests provide `tls.Unaudited` once, in their root `provide` (it scopes its handles per `provide` block).
- Keep `blood lint` free of findings in this workspace.

## Hostile input

A server, and whoever writes a repository's content, is the attacker (adversarial review, 2026-12). Keep:

- Every bound has a refusal test: `githttp.Limits`, and the fixed `MAX_PACK_OBJECTS` and `MAX_TREE_BYTES`. `Limits` isn't `Copy`: past 64 bytes `blood lint` refuses that (`large_copy_struct`), so pass it by borrow and `.clone()` it to keep it.
- `read_subtree` counts the files' paths toward `max_total_bytes` before any blob is fetched, and refuses a name past `max_segment_bytes` and a path past `max_path_bytes` before the path is made.
- Work and memory are bounded across a whole operation, not per item: check before a path is built or a tree queued, count a tree each time it's read, apply each delta group once.
- `parse_tree` refuses every spelling macOS or Windows takes for `.git`, and leaves out names with a `\`.
- Errors don't repeat a refused URL, and a server's words go through `server_text`.
- Still open: `ls_refs` and capability lists are bounded only by `max_response_bytes`; `read_subtree` has no deadline of its own (one per exchange) and walks a caller's path of any depth; control characters in file names are passed on; SHA-1 collisions aren't detected.

## Maintenance routine

`.factory/MAINTENANCE.md`, run by a scheduled routine.

## Exceptions

- This package only adds to Blood's `git`: use `git.Oid`, `git.ObjectKind`, `git.object` and `git.pack` rather than write them here. What stays, and why: `parse_pack`, since `git.pack` reads a pack only with its `.idx`, which a server doesn't send; `commit_tree`, since `git.object.parse_commit` refuses a commit whose author line is broken; `parse_tree` (returning `git.object.Tree`), which also refuses duplicate names, unknown modes and names macOS or Windows take for `.git`; `githttp.Object`, since `git.object.Object` has no id and ours computes it from the data; `githttp.Ref`, since `git.refs.Ref` holds a symbolic ref's target or its id, and `ls-refs` answers both for `HEAD`; `sha1_id`, since `git.Oid.parse` also takes SHA-256 ids.
- `Repo.parse` checks a URL with `http.parse_url`, the client's own parser, and keeps only its refusal of a query and a fragment, which `http.parse_url` accepts.
- The pack entry header and the `OFS_DELTA` distance are read here (`pack.blood`): they're git's own encodings, not LEB128 (`bind.read_uleb128`), and `git.pack` keeps its readers private.
- `read_pkt` reads its four length digits with `std.enc.hex_nibble` rather than `std.bytes.parse_u64(.., 16, ..)`, which reads a prefix of any length, so its end would need checking as well.
- `githttp.testing.listen` and `serve` stay beside `http.listen`/`http.serve_on`: `listen` binds loopback on a free port and answers the port, `serve` turns `http.serve_on`'s errors into one type for `fork`.
- The stand-in server is a second workspace member rather than part of `githttp`, so that consumers of `githttp` don't grant it `.Process`.
