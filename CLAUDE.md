# adyen-sso-metadata

One XML file: the Google Workspace SAML identity provider metadata that Adyen's Customer Area single sign-on reads. There is no application and no code. The repository is public on purpose, because Adyen fetches the file from GitHub (raw URL, branch `main`) without a login. Owner: Platform & Data. `README.md` has the URL and background.

## Run it on a laptop

Nothing runs here: the file is only served by GitHub. What you can do locally is read the file and check that it is valid XML. This needs no login and no cloud access.

macOS / Linux (needs Python 3; on a Mac without it, `xmllint --noout GoogleIDPMetadata.xml` also checks the XML):

```bash
python3 -c "import xml.etree.ElementTree as ET; r = ET.parse('GoogleIDPMetadata.xml').getroot(); print(r.tag.split('}')[1], r.get('entityID'), r.get('validUntil'))"
```

Windows (PowerShell, nothing to install):

```powershell
$r = ([xml](Get-Content -Raw .\GoogleIDPMetadata.xml)).DocumentElement; "$($r.LocalName) $($r.entityID) $($r.validUntil)"
```

Both print three things: `EntityDescriptor`, the entity ID and the "valid until" date. An error means the XML is broken. The real sign-in test happens in Adyen's Customer Area and is not possible from a laptop.

## Test

There is no test suite and no CI. The check above is the test. Also check a new file by eye:

- The root element is `EntityDescriptor` and it contains an `IDPSSODescriptor`.
- The entity ID and the `SingleSignOnService` addresses start with `https://accounts.google.com/`.
- `validUntil` is in the future.
- The file holds only the public `X509Certificate`, no private key.

If anything differs from the old file, say why in the pull request. Also confirm that only `GoogleIDPMetadata.xml` changed (`git status`, `git diff`).

## Making a change

Most changes are a certificate rotation. `README.md` says where to download the new metadata in the Google Admin console. Claude cannot do that step: a person with Google Admin access does it and saves the download under the exact name `GoogleIDPMetadata.xml`, overwriting the old file.

1. `git switch main` then `git pull`.
2. Create a new branch: `git switch -c <short-name>`.
3. Make one small change (for example replace `GoogleIDPMetadata.xml` with the new download).
4. Run the check and the by-eye list above.
5. Commit, push the branch, open a pull request with `gh pr create`.

Never push to `main` and never force-push. A change reaches `main` only through a pull request. Platform & Data own this repository and merge a pull request once two checks have passed:

1. The automatic tests: there is no CI here, so this is the local check: the XML check and the by-eye list under "Test" pass, and for a certificate rotation only `GoogleIDPMetadata.xml` changed.
2. An independent AI review is recorded in the pull request: a review that did not write the change (`/code-review`, or a fresh subagent on the diff) checks it, real findings are fixed, and the result is posted as a pull-request comment starting with `AI review:`.

Do not merge a pull request yourself unless the person you work with is from Platform & Data and says "Put it live" (or "merge it"). Then read the pull request's state on GitHub, make sure both checks are done, and run `gh pr merge <n> --squash --delete-branch`. Never bypass a ruleset, never use `--admin`. If something is wrong after a merge, fix it in a new pull request or revert the merge commit in a pull request. This repository is public, so the pull request text and the AI review comment must hold nothing internal.

After merge: `.github/workflows` does not exist, so nothing is built or deployed. The merged file on `main` is what the raw URL serves to Adyen. Treat every merge as a production change to the company's Adyen login. After a certificate rotation, a person from Platform & Data checks in Adyen's Customer Area that SSO still works; the files do not show whether Adyen reads the file continuously or only on import.

## Rules

- No secrets, keys, tokens or passwords in code, chat, commits or files. This repository is public: everything in it, in commit messages and in PR text is visible to the world.
- Keep only `GoogleIDPMetadata.xml`, `README.md` and `CLAUDE.md` in this repository. Nothing else goes in (no notes, exports, screenshots, scripts, internal links).
- No customer or employee data anywhere, not even as examples.
- Code, comments, commits and PRs in English. The file and README are English; there is no user interface.
- Do not rename `GoogleIDPMetadata.xml` or the `main` branch: the URL Adyen uses would break.
- Do not edit the metadata by hand (entity ID, SSO addresses, certificate, `validUntil`). Replace the whole file with a fresh Google export only.

## Where things are

| Path | What |
|---|---|
| `GoogleIDPMetadata.xml` | The metadata Adyen reads (SAML 2.0 IdP descriptor) |
| `README.md` | URL for Adyen, why it is public, rotation steps, owner |
| `CLAUDE.md` | This file |
