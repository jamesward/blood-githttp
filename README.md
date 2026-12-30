# blood-githttp

[![test](https://github.com/jamesward/blood-githttp/actions/workflows/test.yml/badge.svg)](https://github.com/jamesward/blood-githttp/actions/workflows/test.yml)

A read-only client for remote git repositories over smart HTTP, protocol version 2, for
[Blood](https://github.com/anomalyco/blood), in pure Blood: it never runs `git`. Package and
namespace `githttp`. It adds the network to `git`, Blood's own reader of local repositories:
object ids (`git.Oid`), object kinds, tree entries, deltas and the parsing of commits, trees and
tags are that package's.

> Blood is pre-alpha, and so is this library. HTTPS comes from Blood's `pkg/tls`, which is
> unaudited.

It lists refs (`ls-refs`), fetches objects (`fetch`, with `deepen` and `filter`), parses packs
(OFS_DELTA and REF_DELTA, SHA-1 checked), and reads one directory of
a commit without downloading anything else but the commit and the trees on the way to it.

In `package.blood` (or the `grants` of `workspace.blood`), with Blood's `tls`, whose `tls.Tls`
layer you provide, and the grants its use of Blood's `git`, `http` and `http.tls` needs (`git`
brings `diff` and `walk`, which hold native code; this package calls neither):

```blood
deps: [
    Dep { name: "githttp", source: .Git { url: "https://github.com/jamesward/blood-githttp", branch: "main" }, caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler] }
    Dep { name: "tls", source: .Blood, caps: [.Fs] }
]
grants: [
    Grant { via: ["githttp", "git"], source: .Blood, caps: [.Env, .Fs] }
    Grant { via: ["githttp", "git", "diff"], source: .Blood, allow_ffi: true, allow_callbacks: ["blood_diff_abi_version", "blood_diff_lines", "blood_diff_patch", "blood_diff_unified", "blood_differ_free", "blood_differ_lines", "blood_differ_new", "blood_differ_unified", "blood_edit_find", "blood_edit_replace"] }
    Grant { via: ["githttp", "git", "walk"], source: .Blood, caps: [.Env, .Fs], allow_ffi: true }
    Grant { via: ["githttp", "http"], source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    Grant { via: ["githttp", "http.tls"], source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    Grant { via: ["githttp", "http", "schedule"], source: .Blood, caps: [.Clock] }
    Grant { via: ["githttp", "http", "tls.io"], source: .Blood, caps: [.Fs, .Net] }
]
```

## Reading a directory

```blood
fn read_skills(url: str) -> Vec<githttp.File> needs { githttp.Transport } fails { githttp.Error } {
    let remote = githttp.connect(githttp.Repo.parse(url)?, githttp.Limits {})?
    let refs = githttp.ls_refs(remote, ["HEAD"])?
    let head = githttp.find_ref(refs, "HEAD") ?? fail githttp.Error.Missing(.Ref { name: "HEAD" })
    githttp.read_subtree(remote, head.target(), githttp.Path.parse("skills")?)?
}
```

Provide `githttp.Transport.Live(githttp.HttpConfig {})`. It needs `std.sys.Net`, `Poll`, `Clock`,
`Random`, `TlsRoots` and `Dns`, all in `std.sys.Host`, and a `tls.Tls` layer for HTTPS, such as
`tls.Unaudited`, provided once at `main` or test scope:
`provide { std.sys.Host, tls.Unaudited, githttp.Transport.Live(githttp.HttpConfig {}) } { ... }`.
`read_subtree` makes these requests, each a protocol v2 `fetch`:

1. The commit, with `deepen 1` and `filter tree:0`: the commit alone.
2. For each segment of the path, the tree reached so far, with `filter tree:0`: that tree alone
   (filters apply to what is reachable from a want, not to the want).
3. The directory's tree, with `filter blob:none`: its trees.
4. Its files' blobs, `blob_batch` (256) at a time, with no filter: those blobs alone.

It answers regular and executable files only, with their paths below the directory. Symbolic
links, submodules, names that aren't UTF-8 and names with a `\` are left out. A tree entry named `""`, `.` or `..`,
`.git` (or a name macOS or Windows would take for it), or with a `/`, fails the read.

## Limits

Everything a server sends is untrusted. `githttp.Limits` bounds each HTTP response, each inflated
object, the bytes one pack inflates to, the length of delta chains, and for `read_subtree` the
files and trees counted from the trees before any blob is fetched, and the files' bytes as they
arrive. A size a server declares is checked before anything is allocated for it. Two bounds are
fixed: a pack holds at most 500,000 objects, and `read_subtree` reads at most 32 MiB of trees.

| Field | Default | Bounds |
|---|---|---|
| `max_response_bytes` | 64 MiB | One HTTP response |
| `max_object_bytes` | 32 MiB | One object, inflated or rebuilt from a delta |
| `max_inflated_bytes` | 128 MiB | What one pack inflates to |
| `max_delta_depth` | 4,095 | A chain of deltas |
| `max_files` | 5,000 | `read_subtree`'s files, before any blob is fetched |
| `max_trees` | 5,000 | `read_subtree`'s trees, each time one is read |
| `max_total_bytes` | 32 MiB | `read_subtree`'s files together: their paths, before any blob is fetched, then their contents as they arrive |
| `max_path_bytes` | 1,024 | A path below the directory, checked before it is made |
| `max_segment_bytes` | 255 | A file or directory name, as most file systems allow |
| `blob_batch` | 256 | Blobs asked for in one fetch |

A directory's path isn't counted in `max_total_bytes`, since it isn't kept once its tree is read;
those waiting are at most `max_trees` of at most `max_path_bytes` each.

## Errors

`githttp.Error` says what the caller does next:

- `Missing`: the repository (401, 404 or 410: GitHub answers 401 for a missing or private one),
  a ref, a path or an object isn't there.
- `TooLarge`: a limit was reached, and which.
- `Failed`: the network, an HTTP status, a server that doesn't speak protocol v2 with `fetch`,
  `shallow` and `filter` (`Unsupported`), a broken response (`Protocol`), or an error the server
  reported.

## Tests and the stand-in server

`githttp.Transport` is a service, so a test can answer requests itself or wrap the live one to
see what a server sent.

The workspace's second package, `githttp.testing` (in `testing/`), is a smart HTTP server for
tests: the `http.App` layer `githttp.testing.UploadPack(root, options)` answers with the real
`git upload-pack`, and `init`, `write`, `sh`, `listen` and `serve` build repositories and serve
them on loopback (`readme_tests.blood` shows them together). It runs `git` and a shell, so it's
a test dependency only:

```blood
test_deps: [
    Dep { name: "githttp.testing", source: .Git { url: "https://github.com/jamesward/blood-githttp", branch: "main", path: "testing" }, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
]
```

The tests need `git`, but no network or Docker. `GITHTTP_GITHUB=1 blood test github_tests.blood`
also reads `anomalyco/blood` on GitHub.
