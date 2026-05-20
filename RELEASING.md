# Releasing session-bridge

This fork uses **PyPI Trusted Publishing** (OIDC) — no API tokens stored as
secrets. CI builds and publishes on tag push.

## ⚠️ License blocker

Upstream [`1va7/opal-bridge`](https://github.com/1va7/opal-bridge) does not yet
declare an open-source license. **Do not run a production PyPI release** until
either:

1. Upstream adds MIT / Apache-2.0 / etc., and we mirror that LICENSE file here, **or**
2. We are explicitly authorized by upstream to redistribute under a chosen license, and add the LICENSE file.

TestPyPI dry-runs are fine in the meantime — they're not a real distribution.

## One-time PyPI / TestPyPI setup

Configure trusted publishers (pending publishers, since the project does not yet exist):

### PyPI

1. https://pypi.org/manage/account/publishing/
2. **Add a new pending publisher**
   - PyPI project name: `session-bridge`
   - Owner: `lzfxxx`
   - Repository name: `session-bridge`
   - Workflow name: `release.yml`
   - Environment name: `pypi`
3. In GitHub → repo → Settings → Environments → New environment → name `pypi`
   - Optionally add "Required reviewers" so a human approves every prod publish.

### TestPyPI

Same as above on https://test.pypi.org/manage/account/publishing/, but environment name `testpypi`.

## Release flow

### 1. Dry-run to TestPyPI

```bash
# In GitHub UI: Actions → release → "Run workflow" → target = testpypi
# Verify it appears at https://test.pypi.org/project/session-bridge/
pip install --index-url https://test.pypi.org/simple/ \
            --extra-index-url https://pypi.org/simple/ \
            session-bridge
agent-resume --help
```

### 2. Production release

```bash
# Bump version
$EDITOR pyproject.toml              # version = "X.Y.Z"
$EDITOR CHANGELOG.md                # add release notes for X.Y.Z

git commit -am "Release vX.Y.Z"
git tag -a vX.Y.Z -m "vX.Y.Z"
git push origin main
git push origin vX.Y.Z              # triggers release workflow
```

Tag must match `pyproject.toml` `version` exactly — CI verifies and fails the build otherwise.

### 3. After publish

- The `github-release` job auto-creates a Release with sdist + wheel attached.
- Smoke check from a clean machine:
  ```bash
  pipx install session-bridge
  agent-resume --version
  ```

## Versioning

Pre-1.0: SemVer-ish but minor bumps may include breaking changes
(matches the upstream policy in CHANGELOG).

## Rollback

PyPI does not allow re-uploading the same version. If a release is broken:

1. Yank on PyPI: https://pypi.org/project/session-bridge/X.Y.Z/ → "Options" → "Yank release". Yanked versions stay installable when pinned but disappear from `pip install session-bridge` (latest resolution).
2. Bump to `X.Y.Z+1` with the fix and re-tag.

## Local build verification

```bash
rm -rf dist build
.venv/bin/python -m build
.venv/bin/twine check dist/*

# Smoke install in a throwaway venv
.venv/bin/python -m venv /tmp/sb-test && \
  /tmp/sb-test/bin/pip install dist/session_bridge-*.whl && \
  /tmp/sb-test/bin/agent-resume --help
```
