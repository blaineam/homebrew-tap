# Contributing

Thanks for wanting to help. This is a Homebrew tap with casks for my macOS apps.

## Ways to help

- **Found a bug or have an idea?** Open an issue and tell me what you saw, what you expected, and how to reproduce it. Screenshots are welcome.
- **Want to change something?** Small fixes can go straight to a pull request. For anything bigger, please open an issue first so we can agree on the direction before you spend your time.
- **Found a security problem?** Please don't file it publicly. See [SECURITY.md](SECURITY.md).

## Working on it

Casks live in `Casks/`. If you change one, please check it with Homebrew before opening a pull request:

```sh
brew style --fix Casks/<name>.rb
brew audit --cask --online blaineam/tap/<name>
```

Download URLs should point at my GitHub releases over HTTPS and every cask needs a matching `sha256`. Version bumps normally ride along with an app release, so please open an issue rather than a pull request for those.

## Pull requests

Keep each one focused on a single thing and say in the description what changed and how you checked it. Match the style of the code around your change.

## License

This project is licensed under the [GNU Affero General Public License v3.0](LICENSE). By submitting a contribution you agree that it is released under that same license. There is no separate agreement to sign.

## Be kind

Everyone here is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md). Thank you for being part of this.
