# Bells Core Guix attestations

Builders publish signed checksums for [Bells Core](https://github.com/BellsChain/bellscoin)
releases here. Each builder builds the same source tag and target set independently.

## Layout

- `builder-keys/<signer>.gpg` holds the builder's public OpenPGP key.
- `<version>/<signer>/noncodesigned.SHA256SUMS` lists the original Guix outputs.
- `<version>/<signer>/all.SHA256SUMS` also includes the outputs assembled with
  platform signatures. It is generated when those outputs exist.
- Each manifest has a corresponding detached OpenPGP signature ending in `.asc`.

Use the version without the leading `v`. Compare the same kind of manifest
across builders for the same version and platform set.

## Contribute an attestation

Check out this repository next to `bellscoin`. From the clean, tagged node
checkout, build all agreed targets and verify the per-host checksums. Set
`FINGERPRINT` to your OpenPGP signing key fingerprint and `SIGNER` to your
builder directory name.

```sh
export GUIX_SIGS_REPO="$(cd ../guix.sigs && pwd)"
SIGNER="${FINGERPRINT:?}=${SIGNER:?}" ./contrib/guix/guix-attest
./contrib/guix/guix-verify
```

Verify builder fingerprints independently before importing their public keys
into the GnuPG keyring used by `guix-verify`. Check that the manifest signatures
come from the expected builders. Submit your manifests and signatures for
review along with your public key if you are a new builder.

Public macOS and Windows signing payloads belong in
`BellsChain/bellscoin-detached-sigs`. Keep private keys and credentials out of
both repositories.
