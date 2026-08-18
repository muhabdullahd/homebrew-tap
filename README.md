# Rooster Homebrew Tap

This tap will publish signed, checksummed Apple Silicon (`darwin-arm64`)
artifacts for [Rooster](https://github.com/muhabdullahd/rooster).

The formula is intentionally withheld until the first supported release has a
verified GitHub artifact and bottle. Do not use a source-build fallback: Rooster
v1 promises Apple Silicon behavior only, and successful compilation is not proof
that scheduled wake and closed-lid alarms work reliably.

Once a release is published:

```sh
brew tap muhabdullahd/tap
brew install muhabdullahd/tap/rooster
```

The tap will carry its own audit, bottle verification, clean-install, formula
test, and removal workflows.
