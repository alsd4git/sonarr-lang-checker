# Release procedure

Version `0.1.0` is prepared but has not been tagged or published. The current
installation path is the GitHub default branch. This procedure produces a
GitHub Release with a wheel and source distribution; PyPI publication is a
separate decision tracked in [issue #10](https://github.com/alsd4git/sonarr-lang-checker/issues/10).

## Validate the candidate

From the reviewed source checkout, use the committed dependency lock:

```sh
uv sync --locked --dev
uv run --locked ruff format --check .
uv run --locked ruff check .
uv run --locked pytest -q
uv build
```

The build backend minimum supports the SPDX license metadata declared in
`pyproject.toml`. Inspect the wheel and source archive for the intended Python
modules, README description and MIT license. Their metadata must report the
same version, console entry point and canonical repository/issue URLs.

Test each distribution independently outside the checkout. The following
POSIX-shell commands use the prepared version; change both filenames when
preparing a different version:

```sh
RELEASE_CHECKOUT="$(pwd)"
(
  cd "$(mktemp -d)"
  uvx --isolated --from "$RELEASE_CHECKOUT/dist/sonarr_lang_checker-0.1.0-py3-none-any.whl" sonarr-lang-checker --help
  uvx --isolated --from "$RELEASE_CHECKOUT/dist/sonarr_lang_checker-0.1.0.tar.gz" sonarr-lang-checker --help
)
```

Help and the fixture-based test suite require no Sonarr instance or API key.
Do not use a real media library as a packaging smoke test. Confirm the
supported Python/OS CI matrix on the exact candidate commit; local Linux
checks alone do not establish macOS or Windows acceptance.

## Finalize and publish after approval

1. Agree on the version and obtain explicit maintainer approval to publish.
   Preparing or merging this branch does not publish a release.
2. Keep `project.version` and `uv.lock` aligned. Replace `Unreleased` on the
   prepared version heading with the actual release date, remove its
   unpublished-status sentence, and retain an empty `[Unreleased]` section
   for subsequent work. Re-run the checks for that final commit.
3. Merge the reviewed preparation into `main` and verify the resulting CI.
   Check that the selected remote is `alsd4git/sonarr-lang-checker` and that
   the worktree is clean. Never tag an unmerged feature branch.
4. Create an annotated `v<project.version>` tag on that approved `main`
   commit and push only that tag. The existing `Release` workflow validates
   the tag/changelog, runs tests, builds the artifacts, smoke-tests the wheel
   and creates the GitHub Release. It does not publish to PyPI.
5. Download and verify the actual uploaded artifacts, their metadata and
   clean installations. Then update the English and Italian installation
   examples to the available tag.

If publication is interrupted, inspect the existing tag, workflow run and
Release before retrying. Do not move an existing published tag or silently
replace artifacts under the same version.
