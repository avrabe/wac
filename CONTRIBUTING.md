# Contributing to WAC

This project welcomes contributions for bug fixes, documentation updates, new
features, or whatever you might like. Development is done through GitHub pull
requests.

## Building From Source

To create a debug build of this project from source:

```bash
cargo build
```

For an optimized release build:

```bash
cargo build --release
```

## Testing

Run the test suite with:

```bash
cargo test
```

## Adding a New Crate

When adding a new crate to this repository, it must be accompanied with a
reservation of the crate name on crates.io. This enables this repository to
automatically manage publishing of the crate using trusted publishing.

### Steps for Adding a New Crate

1. **CI will fail** when a new crate is added until the following steps are complete.

2. **Update `ci/publish.rs`** with the name of your crate in the `CRATES_TO_PUBLISH` array.

3. **Publish a dummy crate** to crates.io:
   - Create a small empty crate with a README pointing to this repository
   - Indicate that it's a temporary name reservation
   - This ensures the crate name is reserved before first publication

4. **Set up Trusted Publishing** for the new crate:
   - The workflow filename must be `publish-to-crates-io.yml`
   - The environment name must be `release`
   - This is automatically handled by the GitHub Actions workflow

5. **Crate ownership**:
   - The crate should be exclusively owned by the `bytecodealliance-wac-publish` crates.io user
   - This will require a WAC maintainer to log in, accept the invite, and remove prior owners

After these steps are completed, CI should pass and the crate will be auto-published
from this repository on the next release.

> **Note**: If you're adding a crate which is not published to crates.io, add `publish = false`
> to the crate's manifest.

## Trusted Publishing

This repository uses [Trusted Publishing](https://blog.rust-lang.org/inside-rust/2023/08/30/trusted-publishing.html) 
for crates.io releases. This provides several security benefits:

- **Short-lived tokens**: No long-lived API tokens stored in repository secrets
- **OIDC-based authentication**: Uses GitHub Actions identity for publishing
- **Automatic owner management**: Crates.io handles publisher verification

The publishing workflow is defined in `.github/workflows/publish-to-crates-io.yml` and
uses `rust-lang/crates-io-auth-action@v1` to obtain temporary publishing credentials.

## Release Process

1. **Version bumping**: Use `./publish bump` or `./publish bump-patch`
2. **Verification**: Run `./publish verify` to check publishability
3. **Tag creation**: Push a tag in the format `vX.Y.Z`
4. **Automatic publishing**: GitHub Actions will handle the rest

## License

This project is licensed under the Apache 2.0 license with the LLVM exception.
See [LICENSE](https://www.apache.org/licenses/LICENSE-2.0) for more details.