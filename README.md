# unslop-dist

Public distribution channel for **Unslop** release binaries.

The source code lives in a private repository. This repo exists only to host the
prebuilt static `unslop` binaries so the installer can fetch them without
authentication:

```sh
curl -fsSL https://unslop.cognitive-industries.org/install.sh | sh
```

Each release ships four static tarballs (`{x86_64,aarch64}` × `{linux-musl,apple-darwin}`)
plus a `SHA256SUMS` manifest. The installer verifies the checksum before installing.
