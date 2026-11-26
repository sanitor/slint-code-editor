# Publishing to crates.io

Update the version and run CI. Inspect `cargo package --list`, then run `cargo publish --locked --dry-run`. Authenticate with `cargo login` on the publishing machine and run `cargo publish --locked`. Verify the registry version before tagging the release.
