# Security policy

Thanks for taking the time to look. If you think you have found a security problem, please tell me privately first.

## Reporting a vulnerability

Open this repository's **Security** tab and choose **Report a vulnerability**. That opens a private conversation between you and me; nothing is public until it is sorted out. Please don't open a public issue or pull request for a vulnerability.

A few things that help: what you did, what you expected, what happened instead, and which commit or page you tested. You'll hear back within a few days. This is a one-person project, so a fix may take longer than a reply, but I will keep you posted and credit you if you'd like.

## Supported versions

Only the latest commit on the default branch (what is live or published today) is supported.

## What is in scope

This repository is a Homebrew tap: a few cask files that tell Homebrew where to download my macOS apps. The parts that matter:

- A cask pointing at the wrong download, or a `sha256` that doesn't match the file it names.
- Anything in a cask (`uninstall`, `zap`, install hooks) that would remove or run something it shouldn't.
- Download URLs that aren't HTTPS or aren't under my own GitHub releases.
