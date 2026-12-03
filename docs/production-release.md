# Production release process

1. Merge changes into main through a pull request.
2. Require the CI validation check to succeed.
3. Run the Production Release workflow on main.
4. Verify that the GitHub Release contains:
   - repo-context-mcp-linux-amd64.tar.gz
   - SHA256SUMS.txt
   - provenance.sigstore.json

The release workflow verifies CI for the exact commit,
builds the Linux AMD64 package, audits dependencies,
and publishes signed build provenance.

Deployment consumers must verify the checksum, signed
provenance, source commit, and runtime compatibility
before activating a release.

Use immutable release directories and atomic activation.
Retain the previous known-good release for rollback.

Never include credentials in release artifacts.
