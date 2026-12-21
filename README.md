# Adyen SSO metadata

Public copy of the Google Workspace SAML identity provider metadata that Adyen's Customer Area SSO reads.

- File: `GoogleIDPMetadata.xml`
- URL for Adyen: https://raw.githubusercontent.com/Time-for-Nature-GmbH/adyen-sso-metadata/main/GoogleIDPMetadata.xml

This repository is public on purpose: Adyen fetches the metadata without a login. The file holds only public data (entity ID, SSO address, public signing certificate). It moved here from Bitbucket in December 2026.

## Rules

- Keep only this metadata file, this README and `CLAUDE.md` here. Nothing else goes into this public repository.
- Do not rename the file or the branch, or the URL Adyen uses breaks.
- When the Google signing certificate is rotated (current one and this file valid until 8 February 2031), download the new metadata from the Google Admin console (Apps > Web and mobile apps > the Adyen SAML app), replace the file and commit.

Owner: Platform & Data.
