# Contributing to VIKUS Viewer

Thank you for your interest in VIKUS Viewer. Contributions of all kinds are welcome: bug reports, documentation, examples and code.

## Before you start

- **Found a bug?** Open an issue in the repository it concerns. Include the browser, a link to the affected viewer if it is public, and the relevant part of your `config.json`.
- **Have an idea?** Start a discussion under [Ideas](https://github.com/orgs/vikusviewer/discussions/categories/ideas) or open an issue first, and describe the use case. For larger changes this saves you work, because we can agree on the direction before you write code.
- **Have a question about using the viewer?** Ask in the [Q&A discussions](https://github.com/orgs/vikusviewer/discussions/categories/q-a), see also [SUPPORT.md](SUPPORT.md).

## Pull requests

1. Fork the repository and create a branch from the default branch.
2. Keep the change small and focused on one thing.
3. Test it with a real collection. The Van Gogh example in [vikus-viewer-data](https://github.com/vikusviewer/vikus-viewer-data) works well for this.
4. Make sure existing configurations keep working. Many institutions run the viewer with configurations written years ago, so new options need a default that preserves the current behaviour.
5. Document new configuration options in the README.
6. Describe in the pull request what changed and how you tested it. Screenshots or a short screen recording help a lot for visual changes.

## Setup

Each repository's README explains how to run it locally. The viewer is a static web app, so any local web server is enough.

## Licence

By contributing, you agree that your contribution is released under the licence of the repository you contribute to (MIT for the viewer).

## Conduct

This project follows a [Code of Conduct](CODE_OF_CONDUCT.md). By taking part, you agree to uphold it.
