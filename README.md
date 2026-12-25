# blood-githttp

[![test](https://github.com/jamesward/blood-githttp/actions/workflows/test.yml/badge.svg)](https://github.com/jamesward/blood-githttp/actions/workflows/test.yml)

A read-only client for remote git repositories over smart HTTP, protocol version 2, for
[Blood](https://github.com/anomalyco/blood), in pure Blood: it never runs `git`. Package and
namespace `githttp` (Blood bundles a package named `git`, a reader of local repositories).

> Blood is pre-alpha, and so is this library. HTTPS comes from Blood's `pkg/tls`, which is
> unaudited.

It lists refs (`ls-refs`), fetches objects (`fetch`, with `deepen` and `filter`), parses packs
(OFS_DELTA and REF_DELTA, SHA-1 checked) and commit and tree objects, and reads one directory of
a commit without downloading anything else but the commit and the trees on the way to it.

In `package.blood` (or the `grants` of `workspace.blood`), with the grants its use of Blood's
`http`, `http.tls` and `tls` needs:

```blood
deps: [
    Dep { name: "githttp", source: .Git { url: "https://github.com/jamesward/blood-githttp", branch: "main" }, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
]
grants: [
    Grant { via: ["githttp", "http"], caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    Grant { via: ["githttp", "http.tls"], caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    Grant { via: ["githttp", "tls"], caps: [.Fs] }
    Grant { via: ["githttp", "http", "schedule"], caps: [.Clock] }
    Grant { via: ["githttp", "http", "tls.io"], caps: [.Fs, .Net] }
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

Provide `githttp.Transport.Live(githttp.HttpConfig {})` (it needs `std.sys.Net`, `Poll`, `Clock`,
`Random`, `TlsRoots` and `Dns`, all in `std.sys.Host`). `read_subtree` makes these requests,
each a protocol v2 `fetch`:

1. The commit, with `deepen 1` and `filter tree:0`: the commit alone.
2. For each segment of the path, the tree reached so far, with `filter tree:0`: that tree alone
   (filters apply to what is reachable from a want, not to the want).
3. The directory's tree, with `filter blob:none`: its trees.
4. Its files' blobs, `blob_batch` (256) at a time, with no filter: those blobs alone.

It answers regular and executable files only, with their paths below the directory. Symbolic
links, submodules and names that aren't UTF-8 are left out. A tree entry named `""`, `.` or `..`,
or with a `/` or NUL, fails the read.

## Limits

Everything a server sends is untrusted. `githttp.Limits` bounds each HTTP response, each inflated
object, the bytes one pack inflates to, the length of delta chains, and for `read_subtree` the
files and trees counted from the trees before any blob is fetched, and the files' bytes as they
arrive. A size a server declares is checked before anything is allocated for it.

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
