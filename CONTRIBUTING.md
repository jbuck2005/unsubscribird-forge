# Contributing to unsubscribird-forge

Thanks for your interest! This repository is still at the planning stage (see `HISTORY.md`), so the best way to
help right now is to open an issue with ideas, measurements or pointers.

## Privacy comes first

Training data for un-subscribird comes from real households.

- **Never commit real feeder images, clips or labels**, or anything that could identify a household, such as
  camera serials, IP addresses, hostnames, emails or tokens. Use public datasets or made-up data.
- Models trained on household data stay private and local. Only packs built from public data whose licences
  allow it are published.
- **Before you add a model, dataset or weights file,** check that its licence allows redistribution, and say
  which licence it is in the pull request.

## Branches and pull requests

- Open pull requests against `edge`, not `main`. Name your branch `dev/<topic>`.
- Your pull request is merged as a single commit under the maintainer's name, with a message like
  "Based on #123 by @you", and you're credited there. Your own commit messages and trailers aren't kept.
- **No AI attribution.** Using AI tools is fine, but remove `Co-Authored-By` trailers for AI tools and
  "Generated with" lines. You're responsible for everything you submit.
- A security problem goes through [SECURITY.md](SECURITY.md), not a public issue.

## Code of conduct

Please follow the [code of conduct](CODE_OF_CONDUCT.md).
