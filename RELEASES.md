# Velour Music Releases

GitHub Releases is the official location for downloadable Velour Music release files. Application source code is not published in this repository.

## Release assets

A public release may contain:

- `Velour-Music-vVERSION-unsigned.ipa` — the unsigned iPhone application package.
- `Velour-Music-vVERSION-SHA256.txt` — a SHA-256 checksum for verifying the downloaded IPA.
- Release notes describing user-visible changes and important notices.

GitHub also displays automatically generated “Source code” ZIP and TAR archives for every tag. Those archives contain only the documentation and screenshots committed to this repository; they do not contain the Velour Music application source.

## Important signing notice

An unsigned IPA cannot be installed or launched on a standard iPhone as-is. It must first be signed with a valid Apple signing identity and provisioning profile appropriate for the device and intended distribution method.

Velour Music does not provide certificates, provisioning profiles, signing credentials, or instructions for bypassing Apple platform security.

## Verify a download

On macOS, place the IPA and checksum file in the same folder and run:

```bash
cd "$HOME/Downloads"

EXPECTED="$(cut -d ' ' -f 1 Velour-Music-v1.0.0-SHA256.txt)"
ACTUAL="$(shasum -a 256 Velour-Music-v1.0.0-unsigned.ipa | cut -d ' ' -f 1)"

if [ "$EXPECTED" = "$ACTUAL" ]; then
  echo "Checksum verified."
else
  echo "Checksum mismatch. Do not use this file."
  exit 1
fi
```

Always download release assets from the official repository Release page. Do not trust a redistributed IPA merely because its filename resembles an official release.

## Release support

Questions about official release assets, checksum verification, or signing requirements belong in the **Q&A** Discussion category. Reproducible defects in the app belong in Issues. Security concerns must be reported privately under [SECURITY.md](SECURITY.md).
