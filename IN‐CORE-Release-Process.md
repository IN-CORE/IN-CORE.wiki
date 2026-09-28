_Canonical release process for IN-CORE repositories. Copy onto each repository's wiki as_
_the page **Release Process**, alongside that repo's own short page (listed at the_
_[bottom](#per-repository-pages)). Companions: [CONTRIBUTING.md](https://github.com/IN-CORE/IN-CORE/blob/main/CONTRIBUTING.md)_
_(how to contribute a change)_

| | |
| --- | --- |
| **[Part 1: Conventions](#part-1-conventions)** | [Scope](#scope) · [Branches](#branches) · [Versions](#versions) · [CHANGELOG](#changelog) · [Tags and artifacts](#tags-and-artifacts) |
| **[Part 2: Cutting a release](#part-2-cutting-a-release)** | [Checklist](#pre-release-checklist) · [Steps](#steps) |
| **[Part 3: Reference](#part-3-reference)** | [Superproject](#the-in-core-superproject) · [Per-repo pages](#per-repository-pages) |
| **[Appendix](#known-inconsistencies)** | [Known inconsistencies](#known-inconsistencies) |
---

# Part 1: Conventions

## Scope

| Repositories | Published as |
| --- | --- |
| pyincore, pyincore-viz, pyincore-data, pyincore-incubator | conda + PyPI |
| incore-services, incore-auth, plotting-service, maestro-service, incore-ui, incore-studio, incore-lab, incore-docs, incore-playbook | Docker images |
| incore-helm | Helm chart |
| incore-gallery, incore-data-release | N/A |


## Branches

```
                      ┌──── 59-some-fix ────┐
                      │                     ▼
develop  ──●──────────●─────────────────────●──────────●────────●──▶
            \                                          ▲        ▲
             \                                         │        │
              └──── release-1.23.0 ──●──●──────┐       │  merge back
                    (version bump,   rc builds │       │  (no squash)
                     CHANGELOG, fixes)         ▼       │
main     ──────────────────────────────────────●───────┘
                                               │
                                          tag v1.23.0 ──▶ conda / PyPI / Docker / Helm
```

| Branch | Purpose | Artifact |
| --- | --- | --- |
| `develop` | Integration. All feature and bugfix PRs target this. | `develop` Docker tag |
| `release-<version>` | Stabilization for one release, branched from `develop`. | release candidate |
| `main` | Released code only. Never commit directly. | `latest` + version tags |
| `<issue#>-short-title` | Feature/bugfix work, branched from `develop`. | PR build |

* **Naming.** Feature branches start with the issue number
(`276-add-combined-building-loss-for-wind-wave-and-surge`). Release branches are
`release-<version>` (hyphen).

  > ⚠️ A few repos use `release/<version>` (slash) and their CI only matches that form.
  > Check [Known inconsistencies](#known-inconsistencies) before cutting.

* **What belongs on a release branch:** the version bump, the CHANGELOG entry, and bugfixes found during release testing. 
* **No new features**, those wait for the next release. Anything landing here must also reach `develop` via the [merge back](#6-merge-back-to-develop).

### Squash vs merge

| PR | Method |
| --- | --- |
| feature → `develop` | **Squash and merge** — collapses WIP commits, keeps `develop` readable |
| `develop` → `release-*` | **Merge commit** — never squash |
| `release-*` → `main` | **Merge commit** — never squash |
| `main` → `develop` (merge back) | **Merge commit** — never squash |

Squashing replaces a branch's commits with one *new* commit that has no ancestry link to
the originals. On a release branch that costs you two things:

1. **The merge-back breaks.** Git no longer knows those commits reached `main`, so
   merging back re-applies them as new commits and every fix made on both sides
   conflicts. `main` and `develop` then diverge a little further with every release.
2. **Release history is lost.** "What went into 1.23.0 after we branched?" becomes
   unanswerable, and the tag points at a commit that never existed on the release branch.

## Versions

[Semantic Versioning 2.0.0](https://semver.org/) — `MAJOR.MINOR.PATCH`.

| Bump | When |
| --- | --- |
| **MAJOR** | Backwards-incompatible change to the public interface |
| **MINOR** | Backwards-compatible new functionality |
| **PATCH** | Backwards-compatible bug fixes only |

Notes on "public interface" means per repo kind:

- **pyincore family**: everything importable from the package, plus analysis input and output shapes. Raising the minimum Python or NumPy is **MAJOR** for anyone who cannot move.
- **incore-services**: the REST API in the Swagger reference. Removing an endpoint or changing a response shape is MAJOR; adding an optional field is MINOR.
- **incore-ui / incore-studio / community playbook**: user-visible behavior. No programmatic API, so MAJOR is for a redesign or anything breaking saved user state.
- **incore-helm**: the `values.yaml` contract. Renaming or removing a value is MAJOR.

### Where the version lives

One file per repo is the source of truth; the rest is generated. **Do not hand-edit the generated files.**

| Repository | Source of truth |
| --- | --- |
| pyincore, -viz, -data, -incubator | `<package>/globals.py` → `PACKAGE_VERSION`, applied by `./version.sh <version>` |
| incore-services | `server/build.gradle` → `archiveVersion` |
| incore-ui, incore-studio | `package.json` → `version` |
| incore-helm | `Chart.yaml` → `version` (chart) and `appVersion` (platform) |
| incore-docs | `manual_jb/content/_config.yml` and `restapi/data.json`, two independent versions one for the jupyter book, one for the swagger API Doc|
| incore-auth | **the git tag itself** |
| plotting-service, maestro-service, incore-lab | see the repo's own page |

## CHANGELOG

[Keep a Changelog](https://keepachangelog.com/) format. Newest release on top:

```markdown
## [1.23.0] - 2026-01-15

### Added

- ML enabled Galveston CGE [#641](https://github.com/IN-CORE/pyincore/issues/641)

### Fixed

- Sadigh et al 1997 attenuation model was missing [#390](https://github.com/IN-CORE/incore-services/issues/390)
```

- `## [X.Y.Z] - YYYY-MM-DD`, ISO date.
- Level-3 sections: **Added**, **Changed**, **Deprecated**, **Removed**, **Fixed**,
  **Security**. Omit empty ones.
- One bullet per user-visible change, written for someone *using* the release.
- **Every bullet ends with an issue link** in `[#123](url)` form.

**While developing**, entries go under `## [Unreleased]` at the top; added in the same PR as the change, which is far easier than reconstructing them at release time.

**At release time, on the release branch** (not `develop`, not `main`): rename `## [Unreleased]` to `## [1.23.0] - 2026-01-15`, merge duplicates, drop reverted entries, check every link, and commit it with the version bump. Re-add an empty `## [Unreleased]` later, during the [merge back](#6-merge-back-to-develop).

> Release notes are generated by `sed`-ing this file for the section matching the
> version. **A heading that doesn't match exactly produces empty release notes.**

## Tags and artifacts

**Tags are created on `main`**, after the release PR merges, in the form **`v<version>`**
(`v1.23.0`). In most repos you create a **GitHub release** in the web UI, which creates
the tag and triggers publishing (`on: release: types: [published]`).

Two exceptions: **incore-helm** and the **IN-CORE superproject** tag automatically on
push to `main`, reading the version from `Chart.yaml` / `tags.json`. Do not tag those by
hand.

> ⚠️ `incore-auth` and `incore-helm` tag **without** the `v` prefix — see
> [Known inconsistencies](#known-inconsistencies).

### Making the release on GitHub

On the repo's **Releases** page → **Draft a new release**:

1. **Choose a tag**: type the new tag (`v1.23.0`) and pick *Create new tag:... on publish*. Don't push the tag beforehand; let the release create it.
2. **Target** is the branch being released: `release-1.23.0` for a candidate, `main` for the final release.
3. **Title**: the tag name.
4. **Description**: paste the CHANGELOG section for this version.
5. **Set as a pre-release** : tick for a candidate, leave clear for a final release.
6. **Publish release.**

> **Pushing a tag is not enough.** The publish workflows fire on
> `on: release: types: [published]`, so a bare `git push --tags` creates the tag and
> publishes nothing. It has to be a published GitHub release.

### Release candidates

For conda/PyPI repos the switch is **the tag name alone**. The workflows strip digits and
dots from the version; anything left over means pre-release:

| Tag | PyPI | conda label |
| --- | --- | --- |
| `v1.23.0` | pypi.org | `main` |
| `v1.23.0rc1` | **test.pypi.org** | **`rc`** |

Use `rc<n>` with no separator (`v1.23.0rc1`, `v1.22.0rc4`) — a valid
[PEP 440](https://peps.python.org/pep-0440/) pre-release, so it sorts *before* the final
release. Not `v1.0.0.beta.1` or `release-beta-1`; both have been used historically and
neither sorts correctly.

```bash
conda install -c in-core/label/rc pyincore
pip install -i https://test.pypi.org/simple/ --pre pyincore
```

For Docker repos the **branch** decides instead:

| Branch | Image tag |
| --- | --- |
| `develop` | `develop` |
| `release/*` | `<version>-rc` |
| `main` | `latest`, `1.30.0`, `1.30`, `1` |
| PR | `PR-<number>` |

The cascading tags on `main` mean a deployment pinned to `1.30` picks up patch releases.

### Where things land

| Artifact | Destination | Trigger |
| --- | --- | --- |
| conda package | [anaconda.org/IN-CORE](https://anaconda.org/IN-CORE), `main` or `rc` label | GitHub release |
| Python package | PyPI or Test PyPI | GitHub release |
| Docker images | `hub.ncsa.illinois.edu/incore/*`, some also Docker Hub | push to `develop` / `release/*` / `main` |
| Helm chart | `https://opensource.ncsa.illinois.edu/charts` | push to `main` |
| Documentation | `https://tools.in-core.org` | push to incore-docs branches |

Credentials are repository secrets (`PYPI_API_TOKEN`, `CONDA_INCORE_TOKEN`, `HUB_USERNAME`/`HUB_PASSWORD`, `HELM_USERNAME`/`HELM_PASSWORD`, `GH_TOKEN`); only repo admins can rotate them. Merging to `main` and publishing a release require write access; in practice releases are cut by the dev team (`IN-CORE/core-dev`).

---

# Part 2: Cutting a release

## Pre-release checklist

Run through this on the release branch, before opening the PR to `main`.

**Code**

- [ ] CI green on the release branch
- [ ] Tests actually ran: several repos' CI does not cover them; check the repo's page and run them locally if so
- [ ] No new features landed since the branch was cut
- [ ] If any dependency changed: files regenerated **and the environment rebuilt** before the test run; a stale env gives a misleading pass

**Version and CHANGELOG**

- [ ] Version bumped in the repo's source-of-truth file
- [ ] `## [Unreleased]` renamed to `## [X.Y.Z] - YYYY-MM-DD`, every bullet linked
- [ ] Bump matches the actual scope of change ([semver](#versions))
- [ ] Downstream minimums bumped where needed (e.g. pyincore-viz requiring a new pyincore)

**Integration**

- [ ] RC published and installed from `in-core/label/rc` or Test PyPI
- [ ] RC smoke-tested against the dev deployment
- [ ] `incore-docs` example notebooks still run against the RC
- [ ] ⚠️ Cross-repo compatibility checked: a pyincore release usually needs **matching pyincore-viz, incore-lab and plotting-service releases**

## Steps

Using `pyincore` 1.23.0 as the example.

### 1. Cut the release branch

```bash
git checkout develop && git pull
git checkout -b release-1.23.0
git push -u origin release-1.23.0
```

`develop` is now open for 1.24.0 work again.

### 2. Bump the version, finalize the CHANGELOG

```bash
./version.sh 1.23.0        # repos that have it
```

Rename `## [Unreleased]` to `## [1.23.0] - 2026-01-15`, tidy the entries, check the links.

```bash
git commit -am "Release 1.23.0" && git push
```

### 3. Publish a release candidate

Create a GitHub **pre-release** tagged `v1.23.0rc1` targeting `release-1.23.0`, ticking
*Set as a pre-release*. Install it and work the [checklist](#pre-release-checklist). Fix
anything found **on the release branch**, then tag `v1.23.0rc2` and repeat.

### 4. PR into `main`

Open `release-1.23.0` → `main`, get it reviewed, and **merge with a merge commit — do not
squash**.

### 5. Publish

Create a GitHub **release** tagged `v1.23.0` targeting `main`, with the CHANGELOG section as the body. CI publishes to PyPI and the conda `main` label and attaches the artifacts.

> *Skip this for incore-helm and the superproject — merging to `main` releases them
> automatically.*

### 6. Merge back to `develop`

`main` now has commits `develop` lacks: the version bump, the CHANGELOG finalization, and any fixes made during release testing.

```bash
git checkout develop && git pull
git merge --no-ff main
# resolve, then re-add the Unreleased section
git commit && git push
```

Or PR `main` → `develop` and **merge with a merge commit**. Two things to get right:

- **Never squash this merge** — that is what makes the *next* release's merge-back conflict.
- **Re-add `## [Unreleased]`** above the new version section so the next contributor has somewhere to write. The CHANGELOG is the usual conflict here: keep both sections, `## [Unreleased]` on top.

### 7. Update the superproject

See below.

---

# Part 3: Reference

## The IN-CORE superproject

[IN-CORE/IN-CORE](https://github.com/IN-CORE/IN-CORE) pins one tested combination of the component repos as git submodules. A release here is a **platform release**: "these 12 component versions work together." It has **only `main`**, no GitFlow.

**`tags.json` is the source of truth**, mapping each submodule to its pinned tag plus the platform's own version:

```json
{ "in-core": "v6.3.0", "incore-auth": "1.7.1", "pyincore": "v1.22.0", ... }
```

`update.sh` reads it, checks each submodule out at its tag, and regenerates the "Current
Release" table in `README.md`.

**To release the platform**, after the component releases are done:

1. Edit `tags.json`: bump `in-core`, set each component to its new tag. Unchanged components keep theirs.
2. Run `./update.sh` and **commit whatever it produces**.
3. Add the CHANGELOG entry under `## [6.4.0] - YYYY-MM-DD` with the components that changed and the highlights.
4. PR into `main`, review, **merge with a merge commit**.
5. CI creates tag `v6.4.0` and the release. Nothing by hand.

Two traps:

- `.github/workflows/release.yaml` runs `./update.sh` on every push and PR and **fails** if the result differs from what is committed. That guard keeps `tags.json`, the submodule pointers and the README table in agreement — so never skip step 2.
- Release notes come from the CHANGELOG section matching the `in-core` version exactly. A mismatched heading gives empty notes.

**Adding a component:** add it to `tags.json` and run `./update.sh`, it will `git submodule add` anything missing. `maestro-service` is released but **not** tracked here, so it is pinned by no platform release.

## Per-repository pages

_Short pages recording each repo's specifics — version file, artifacts, branch form, traps._

[pyincore](pyincore.md) · [pyincore-viz](pyincore-viz.md) · [pyincore-data](pyincore-data.md) · [pyincore-incubator](pyincore-incubator.md) · [incore-services](incore-services.md) · [incore-auth](incore-auth.md) · [plotting-service](plotting-service.md) · [maestro-service](maestro-service.md) · [incore-ui](incore-ui.md) · [incore-studio](incore-studio.md) · [incore-lab](incore-lab.md) · [incore-docs](incore-docs.md) · [incore-helm](incore-helm.md) · [IN-CORE](IN-CORE.md)

---

## Known inconsistencies

Real differences as they stand today. Check your repo's page before assuming the general
rule applies.

**Release branch naming is split; and it's load-bearing.**

| Form | Repositories |
| --- | --- |
| `release-<version>` | pyincore, pyincore-incubator, incore-auth, incore-ui (since 1.5.0), incore-docs (since 4.0), incore-studio, maestro-service, plotting-service, incore-helm |
| `release/<version>` | incore-services (all releases), incore-lab |
| `Release-<version>` | one stray in incore-helm: `Release-1.36.0` |

CI in `incore-services` and `incore-ui` only special-cases `release/*`:

- **incore-services** checks `if [[ $GITHUB_REF =~ "release/" ]]` before setting the `-rc` Docker tag. A `release-1.31.0` branch gets tagged `testing` instead.
- **incore-ui** triggers on `branches: [main, develop, 'release/*']`, but its actual release branches are `release-1.16.0` — **so pushes to them build nothing at all.** No RC image is produced. Same for **incore-docs**.

**Tag prefixes.** Most repos use `v1.23.0`. Exceptions: **incore-auth** (`1.7.1`; no `v` correctly, because versioneer has `tag_prefix=""`), **incore-helm** (`1.38.0` — CI generates it from `Chart.yaml`), **incore-data-release** (`v.6.1.0` — a typo),
**incore-studio** (old `v1.0.0.beta.1` and `release-alpha-1`…`release-beta-1`, neither of which sorts correctly).

**CHANGELOG.** `incore-auth` uses `#` for version headings where everyone else uses `##`, and is behind; newest entry 1.6.0 against released 1.7.1.

**No release branch at all.** `pyincore-data` and `pyincore-viz` have released versions and correctly-formed tags but no `release-*` branches; releases were cut some other way.