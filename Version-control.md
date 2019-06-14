# Versioning

[Semantic versioning](http://semver.org/) is a method of numbering release versions that
aims to help users understand the implications of upgrading from one
[release](#what-is-a-release) to another. Semantic version numbers take the
form `major.minor.patch`, where:

- Bug fixes increment the `patch` number (e.g. `1.0.0` to `1.0.1`)
- New features increment the `minor` number and reset `patch` (e.g. `1.0.1` to
`1.1.0`)
- Changes to the public API (breaking changes) increment the
`major` version and reset `minor` and `patch` (e.g. `1.1.2` to `2.0.0`)

## What is a release?

Technically, a release of `code-gov-front-end` or any of the other components that makes up 
Code.gov  "lives" in 2 places:

1. GitHub as a [tag]([https://git-scm.com/book/en/v2/Git-Basics-Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging)) and corresponding [release](https://github.com/GSA/code-gov-front-end/releases)
2. On [npm](https://docs.npmjs.com/about-npm/index.html) as a release of the [`code-gov-front-end` package](https://www.npmjs.com/settings/code.gov/packages) with the same version number as the GitHub release