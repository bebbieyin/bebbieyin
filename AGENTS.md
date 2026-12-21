# Agent notes

- `private/` holds the unencrypted source for the password-protected pages. It is gitignored and is the only copy.
- Avoid `git clean -x` (and `-X`) in this repo, because it would delete `private/`.
