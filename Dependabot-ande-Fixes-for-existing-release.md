The job fails at the **Publish GitHub Release** step, not during testing or package creation.

The log reports:

```text
a release with the same tag name already exists: v0.8
```

The failing command is [`.github/workflows/release.yml` lines 89–93](https://github.com/bferdinandus/ThrottleX/blob/a90f15bc8250bf0de1a656c26c2af342940f1d7d/.github/workflows/release.yml#L89-L93):

```yaml
gh release create "${RELEASE_TAG}" "${DEB_FILE}" \
  --title "Release ${RELEASE_TAG}" \
  --generate-notes
```

`gh release create` is not idempotent: it exits with code 1 when `v0.8` already exists. This can happen when rerunning a workflow or when a release was created before a later step failed.

Replace the publish step with logic that uploads the package to an existing release and creates the release only when it does not exist:

```yaml
      - name: Publish GitHub Release
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          set -euo pipefail

          RELEASE_TAG="${{ steps.build_package.outputs.release_tag }}"
          DEB_FILE="${{ steps.build_package.outputs.deb_file }}"

          if gh release view "$RELEASE_TAG" >/dev/null 2>&1; then
            echo "Release $RELEASE_TAG already exists; uploading package"
            gh release upload "$RELEASE_TAG" "$DEB_FILE" --clobber
          else
            gh release create "$RELEASE_TAG" "$DEB_FILE" \
              --title "Release ${RELEASE_TAG}" \
              --generate-notes
          fi
```

`--clobber` makes reruns safe even when the `.deb` asset already exists.

The Node 20 deprecation warning is unrelated to the failure. The actual failure is the attempt to create the already-existing `v0.8` release.

---

You do not need to use Node.js in your project for this warning to appear. GitHub Actions internally runs JavaScript-based actions using Node.js. In your workflow, both:

- `actions/checkout@v4`
- `actions/setup-dotnet@v4`

are JavaScript actions. They run on Node even though your project is .NET-only.

The warning is informational and does not indicate a problem with your project. The current action versions have already moved to Node 24, so update the workflow action references to their current major versions:

```yaml
steps:
  - name: Checkout repository
    uses: actions/checkout@v6
    with:
      fetch-depth: 0

  - name: Setup .NET SDK
    uses: actions/setup-dotnet@v5
    with:
      dotnet-version: '10.0.x'
```

The warning in the referenced run likely comes from the older `@v4` actions. For example, `actions/checkout` and `actions/setup-dotnet` now declare `using: node24` internally; your workflow does not need to install or configure Node.js directly.

You can also update the release action version if you use one elsewhere:

```bash
grep -R "uses: actions/" .github/workflows
```

Then update outdated action versions, especially any actions still using Node 20. Dependabot can automate future GitHub Actions updates; GitHub recommends keeping action dependencies current in its [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use).

Do **not** add this workaround unless necessary:

```yaml
env:
  ACTIONS_ALLOW_USE_UNSECURE_NODE_VERSION: true
```

That only suppresses the transition warning while allowing an older, unsupported Node runtime. Updating the actions is the proper fix. GitHub’s documentation also notes that the Node version used by an action is separate from the Node version in your project: [Building and testing Node.js](https://docs.github.com/en/actions/tutorials/build-and-test-code/nodejs).

---

Create this file in your repository:

`.github/dependabot.yml`

```yaml
version: 2
updates:
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
```

Commit it:

```bash
mkdir -p .github
cat > .github/dependabot.yml <<'EOF'
version: 2
updates:
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
EOF

git add .github/dependabot.yml
git commit -m "Configure Dependabot for GitHub Actions"
git push
```

For your `ThrottleX` workflow, Dependabot will inspect action references such as:

```yaml
uses: actions/checkout@v4
uses: actions/setup-dotnet@v4
```

When newer versions are available, it will create a pull request updating them, for example:

```diff
- uses: actions/checkout@v4
+ uses: actions/checkout@v6

- uses: actions/setup-dotnet@v4
+ uses: actions/setup-dotnet@v5
```

Your existing tests and workflow checks can then run against that pull request before you merge it. Dependabot checks weekly and continues creating update pull requests as new action versions are released.

You can optionally group all GitHub Actions updates into one pull request:

```yaml
version: 2
updates:
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
    groups:
      github-actions:
        patterns:
          - "*"
```

The official documentation is [Keeping your actions up to date with Dependabot](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/secure-your-dependencies/auto-update-actions).