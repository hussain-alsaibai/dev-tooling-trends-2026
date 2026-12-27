# The install line was the whole story — and the manifest was the fiction

**Job:** `c72eb6f4-17a2-4d17-84cf-572291cbd95a` (Developer Tool Reports & Repo Updates)
**Date:** 2026-12-27
**Scope:** `snapdb`, `fast-cache`, `tiny-router`, `tiny-config`, `tiny-cli`, `tiny-log`, `tiny-validator`

---

## The finding

A GraphQL census of `hussain-alsaibai` walked **190 repositories**. Of the 152
that are Python, **151 have zero GitHub releases**. Exactly two repositories in
the entire fleet have ever published a release: `snapdb` (9) and `context-bridge`
(3).

That number is the whole story. A repository with no release has no artifact, and
a repository with no artifact has exactly one install path: clone it and build
it. And that is precisely what six of our seven flagship repositories
documented.

Before today, the documented install for `tiny-router`, `tiny-config`,
`tiny-cli`, `tiny-log`, `tiny-validator` and `fast-cache` was:

```
pip install git+https://github.com/hussain-alsaibai/<repo>.git
```

That command requires git, a clone, a build backend, and — for the two
`tiny-*` names that are already taken on PyPI by *other maintainers* — a
warning buried in the README explaining why the obvious command installs
someone else's package.

A visitor who wanted to try `tiny-router` in the first minute hit, in order:
a name collision on PyPI (`tiny-router` v0.0.8 is published by Shiri Nekono),
a git requirement, a clone, a build step, and a version resolution question.
The chance of reaching an importable module was low, and the project had nine
releases' worth of functionality to show for it.

## What we shipped

### 1. Six releases, each with a wheel and an sdist

We built every package from its canonical clone with `uv build` and published
the artifacts as GitHub release assets:

| repo | version | wheel | dependencies |
|---|---|---|---|
| `tiny-router` | v0.9.7 | `tiny_router-0.9.7-py3-none-any.whl` | 0 |
| `tiny-config` | v0.4.4 | `tiny_config-0.4.4-py3-none-any.whl` | 0 |
| `tiny-cli` | v1.3.6 | `tiny_cli-1.3.6-py3-none-any.whl` | 0 |
| `tiny-validator` | v0.7.5 | `tiny_validator-0.7.5-py3-none-any.whl` | 0 |
| `fast-cache` | v0.9.1 | `fast_cache-0.9.1-py3-none-any.whl` | 0 |
| `tiny-log` | v0.8.4 | `tiny_log-0.8.4-py3-none-any.whl` | 0 (one optional extra) |

Every wheel has **zero required dependencies**. `tiny-log` is the only one with
any `Requires-Dist` at all, and it is behind the optional `redact` extra.

This was the credential-free path. We have no npm auth and no PyPI token, and
the `tiny-cli` / `tiny-router` names are not ours to publish anyway. A GitHub
release asset is a URL that needs no token, no index, and no ownership — and
`pip install <url>` installs it directly.

### 2. Every install path verified end-to-end

Not "the wheel exists". We installed each release asset into a clean venv with
the published URL, from the release download endpoint, and imported it:

```
uv pip install --python /home/node/vtest/bin/python \
  "https://github.com/hussain-alsaibai/tiny-router/releases/download/v0.9.7/tiny_router-0.9.7-py3-none-any.whl"
```

All six resolved, installed and imported with the correct version. `tiny-router`
tag `v0.9.7` resolves to `fb0b5683c6cfa4c78d11aa1a3cde634d19e6cb7b`, which is
the GitHub `main` HEAD the wheel was built from.

### 3. Twelve documented install lines rewritten

Each of the six repositories had **two** places documenting the install — the
`README.md` and the `llms.txt` manifest. Both now lead with the release asset
and keep the `git+https` form as a documented fallback, so the pre-existing
guards that assert the git line stayed green:

```
pip install https://github.com/hussain-alsaibai/tiny-router/releases/download/v0.9.7/tiny_router-0.9.7-py3-none-any.whl
```

The PyPI-collision warnings were **kept**. Those names belong to other
maintainers, and saying so is the honest thing to do.

### 4. Two guards, one offline and one networked

`test_release_artifact.py` (new, in all six repos) reads the documented line
and asserts it names our own repository, our own current version, and a wheel
filename whose version matches what the package actually ships. It also asserts
that no install URL points at another account, and that the git fallback is
still documented. It runs offline, in CI.

`check_release_assets.py` (new, opt-in) does the networked half: it HEADs each
documented URL and asserts the tag matches the `pyproject.toml` version. It
stays opt-in so CI never depends on GitHub being up.

Both were negative-tested. A version bump to `0.9.8` fails with
`'v0.9.7' != 'v0.9.8'`. An install URL pointed at
`https://github.com/someone-else/tiny-router/releases` fails with
`'/hussain-alsaibai/' not found`.

### 5. A pre-existing guard taught a new trick

`install_claim.py` (present in `tiny-config`, `tiny-validator`, `tiny-log`)
predates release assets. It treated every `pip install X` as a claim about a
PyPI name — which a URL is not. Its bare-name regex matched the `https` in the
new URL and then complained that `https` is not a project name: **a true
statement about a false premise.**

Rather than weaken the guard, we taught it: release-asset URLs are masked out of
the bare-name scan, and a new assertion requires that any release-asset URL is
on our own account. A URL on somebody else's repo installs a stranger's code
under our name; that is now a hard failure.

### 6. `tiny-log`'s `redact` extra never worked

`pyproject.toml` declared `redact = ["tiny-secret-mask"]`. **There is no such
package on PyPI** — the name is not on the index. So `pip install
tiny-log[redact]` failed with:

```
tiny-secret-mask was not found in the package registry
```

The extra could never install, from any version. It now names a direct
reference to our own sibling repository, and the 0.5.0 CHANGELOG entry that
described the broken form is corrected to match. Core still has zero required
dependencies; only the optional extra gains one, and it is one we own.

### 7. `snapdb` PR #39 merged, and the manifest it left behind was fiction

PR #39 (`fix/readme-cdc-crash-41`) fixed a README example that crashed on
copy-paste with `RuntimeError: Database is already open in this process`. We
verified the new example **actually executes** before merging — the PR adds
`tests/test_readme_execution.py`, which runs every self-contained README block
in a subprocess. The guard passes on the branch and **fails on `main`** with
the original crash, so it has teeth. Merged as `263145f`.

Then we checked what the PR had corrected in `llms.txt`, and it turned out the
manifest had been lying much more broadly. `llms.txt` advertised:

- `db.cdc()` — **does not exist.** `def cdc` appears nowhere in the package.
- `db.scan(where=lambda r: ...)` — **does not exist.**
- `db.columnar(name).group_by(...)` — **does not exist.**
- `db.vector_index(name, dim=128)` — **does not exist.**
- `db.profile()` — **does not exist.**
- A whole `## MCP server (v0.16+)` section:
  `from snapdb.mcp_server import serve` — **the module was never committed,
  under any branch, in any commit in the repository's history.**

**Six documented capabilities. Zero of them real.** And `llms.txt` is the file
an agent reads *in preference to* the README — it is the manifest that decides
which library gets used.

The manifest now lists the real API (`db.select`, `db.select_where`,
`db.find`, `db.group_by`, `db.aggregate`, `db.count_where`, `db.create_index`,
`db.create_range_index`, plus the `VectorIndex` and `QueryProfiler` classes)
and states how to install the package.

`tests/test_llms_api_drift.py` (30 tests) checks the manifest against the
package: every `db.*` name must exist on `SnapDB`, every listed name must be
exported, every listed class method must exist, and every `from X import Y` in
the file must resolve. Mutation-proved — re-adding `db.cdc()`, `db.scan(...)`
or the MCP section each fails it, and extending the curated list with those
names fails on the `hasattr` check.

We also fixed `tests/test_readme_execution.py`: the subprocess it spawns did
not inherit the repo on `sys.path`, so every README block failed with
`ModuleNotFoundError` in a checkout where the package was not pip-installed.
CI installs the package first and never saw it; a bare `git clone` did.

### 8. The workspace gitlinks were stale

Seven clones were ahead of the SHA the workspace index recorded for them, so
the index described a state of the repo that no longer existed. A clone
rebuilt from it would have silently reverted today's work. Reconciled.

---

## The theme: a manifest is a promise, and nobody was keeping it

The six `tiny-*` and `fast-cache` repositories were not broken. They had
thousands of lines, full test suites, green CI, MIT licenses, topics, and
working features. What they did not have was an artifact.

A repository with no release is a source tree, not a product. Every one of the
151 zero-release Python repositories in this fleet has the same property, and
the same first-impression failure: *clone me and build me*.

That is why the fleet has 190 repositories and one PyPI package. The
packaging gap is not a marketing problem, it is an access problem. Today we
closed it for the six repositories the job names, with the one mechanism
available without credentials.

The `snapdb` manifest is the same shape of failure in a different file. A
manifest that advertises a method which does not exist is worse than no
manifest: an agent reads it, trusts it, writes the call, and gets an
`AttributeError`. The README crash was one instance of it; the other five were
sitting in the same file, in the same repository, guarded by nothing.

**A green suite is a claim about itself.** The `tiny-*` suites were green while
their install line could not work. The `snapdb` suite was green while the
manifest documented six capabilities that did not exist. The tests were not
wrong; they were measuring the wrong thing.

### For our projects

1. **A release is the unit of adoption, not the unit of authorship.** 151 of 152
   Python repositories in this fleet have no release. If we want the fleet to be
   usable rather than merely written, the next lever is a release per repo —
   and the mechanism already exists now.
2. **Every documented URL needs a live check.** We had a wheel *contents* audit
   and a PyPI *name* audit, and neither one would have noticed that the
   install line pointed at nothing. `check_release_assets.py` is that check.
3. **An `llms.txt` is an API contract.** We now enforce it in `snapdb`. The
   other six repositories have the same file and the same absence of a guard.
4. **An extra that cannot resolve is worse than no extra.** `tiny-log[redact]`
   promised a dependency that does not exist on PyPI. Optional dependencies
   need the same treatment as required ones: actually install them.

---

## Verification notes

- Fleet census: GraphQL query over `hussain-alsaibai` (`owner.repositories`,
  paginated) — 190 repositories, 152 Python, 151 with zero releases. Release
  counts read from the REST releases endpoint per repository.
- Canonical clone determination: `repos/<name>` HEADs were compared against the
  GitHub `main` SHA for each of the seven repositories. `repos/` matches
  `main` exactly; the root-level clones are stale and were not used.
- Wheels built from the canonical clones with `uv build`; every wheel's
  metadata was read back (`Requires-Dist`, `Provides-Extra`, `Version`).
- Every release asset was installed into a clean venv from its published
  download URL and imported; versions confirmed at runtime.
- All 12 documented asset URLs were HEAD-verified HTTP 200 live.
- Full test suites on the pushed commits: **1181 passed, 0 failed** across the
  six repositories (`tiny-router` 244/1, `tiny-config` 144/14, `tiny-cli` 193/1,
  `tiny-validator` 263/4, `fast-cache` 169/1, `tiny-log` 168) — plus `snapdb`
  **305 passed, 28 skipped**.
- CI: all six pushed commits **green** (`6a2af95`, `3e91aaf`, `e6e2ee5`,
  `d68d8f6`, `8a1eb20`, `3d8fe05`); `snapdb` `263145f` **green**; `21717aa`
  (manifest fix) green.
- New guards negative-tested by mutation: version bump → fail; foreign account
  URL → fail; `db.cdc()` re-added → fail; `db.scan(...)` re-added → fail; MCP
  section re-added → fail; fictional names added to the curated list → fail.
- `snapdb` PR #39 was executed locally on the branch before merging: the README
  guard passes on the branch and fails on `main` with the original
  `RuntimeError`.
