# Skill Publish

**Prove which exact Skill bytes your repository published. Keyless: your repository's own GitHub identity signs.**

Part of [Mago SKI](https://github.com/mago-foundation/mago-ski), the Skill Key Infrastructure.

```yaml
# .github/workflows/publish-skills.yml
on:
  push:
    branches: [main]   # or, to sign only releases: release: {types: [published]}
permissions:
  contents: read
  id-token: write       # lets actions/attest request a short-lived signing certificate
  attestations: write   # lets it store the attestation on GitHub
jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: mago-foundation/skill-publish@v0.6.0
```

It runs the [Skill Check](https://github.com/mago-foundation/skill-check) on every Skill; if any fails, nothing is signed. Then it signs one published-by statement covering every Skill's exact bytes, its declaration and what its files contain, with GitHub's `actions/attest`. On public repositories the statement goes into the public Sigstore transparency log, which nobody, including the Mago Foundation, can edit. There is no key to create or keep.

It states who published which bytes. It does not say a Skill is safe.

After signing, the job summary offers a README badge that states the claim, `Mago SKI | published-by owner/repo`, and links to your repository's attestations.

Run it on release or on pushes to a protected branch. It refuses `pull_request`, `pull_request_target` and `workflow_run` events. Runs on Linux, macOS and Windows runners; on Windows, check out with `core.autocrlf=false` (or `.gitattributes`) so signed bytes match Linux and macOS checkouts.

## Inputs and outputs

| | Name | |
|---|---|---|
| Input | `path` (default `.`) | Folder to search for Skills |
| Input | `require-manifest` (default `false`) | Refuse to sign when a Skill has no USF declaration |
| Output | `bundle-path` | The Sigstore bundle |
| Output | `attestation-url` | The attestation on GitHub |

## Verifying

Anyone can check an attestation against the bytes they have on Linux, macOS or Windows, in one command (downloads the attestation from GitHub, Sigstore's trusted root through TUF, and checksum-pinned Cosign on Linux, macOS and Windows x64; pass `--cosign` elsewhere):

```sh
npx @mago-foundation/mago-ski attestation verify ./skills/release-notes \
  --repo acme/skills --repo-id 123456789
```

Add `--bundle`, `--trusted-root` and `--cosign` to check offline.

Full reference: [Publish](https://github.com/mago-foundation/mago-ski/blob/main/docs/hosts/publish.md).

## License

Apache-2.0. Copyright 2026 The Mago Foundation.
