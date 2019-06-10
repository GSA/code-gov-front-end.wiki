# code-gov-front-end release process

This is our official process for releasing new versions.

## Table of contents

1. [Principles](#principles)
2. [Versioning](#versioning)
    1. [What is a release?](#what-is-a-release)
3. [Release process](#release-process)
    1. [Before you get started](#before-you-get-started)
    1. [Publishing a new release](#publishing-a-new-release)

## Principles

1. Follow well-established [versioning practices](#versioning)
2. Provide detailed notes for each [release](#what-is-a-release)
3. Encourage contributions and thank contributors for their hard work

## Versioning

[Semantic versioning](http://semver.org/) is a method of numbering release versions that
aims to help users understand the implications of upgrading from one
[release](#what-is-a-release) to another. Semantic version numbers take the
form `major.minor.patch`, where:

- Bug fixes increment the `patch` number (e.g. `1.0.0` to `1.0.1`)
- New features increment the `minor` number and reset `patch` (e.g. `1.0.1` to
`1.1.0`)
- Changes to the public API (breaking changes) increment the
`major` version and reset `minor` and `patch` (e.g. `1.1.2` to `2.0.0`)

### What is a release?

Technically, the release of the Code.gov core front-end code "lives" in 2 places:

1. GitHub as a [tag]([https://git-scm.com/book/en/v2/Git-Basics-Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging)) and corresponding [release](https://github.com/GSA/code-gov-front-end/releases)
2. On [npm](https://docs.npmjs.com/about-npm/index.html) as a release of the [`code-gov-front-end` package](https://www.npmjs.com/settings/code.gov/packages) with the same version number as the GitHub release

## Release process

### Git workflow

- We have three main branches that are never deleted:
    - `master` contains changes being prepped for a release, is always deployable
    - `federalist-prod` always points to the latest release
    - `federalist-stag` used for testing and review of new features
- When introducing a change (feature, bug fix, etc.):
    1. Branch off `master`:

            git pull origin master
            git checkout -b feature-foo origin/master

    2. Name your branch pretty much anything except `master`, `federalist-`, or
    with the `release-` or `hotfix-` prefix. Suggested prefixes include
    `refactor-`, `feature-`, `docs-`,  `issue#`, and `patch-`.
    3. File your pull request to merge into the `master` branch.

### Publishing a new release

⚠️ In these docs, `{{ version }}` should always be replaced with the semantic version number, i.e. `1.2.1` ⚠️

### Before you get started

- [ ]  On master, run `npm run update-data` and commit the changes. This will update the filtering options for the new release if changes were made.
- [ ]  Generate a new [sitemap](https://github.com/GSA/code-gov-site-map-generator).
- [ ]  Update any other [`code-gov-front-end`](https://github.com/topics/code-gov-front-end) components as needed.
- [ ]  Close all running processes in the terminal.

### Create the release branch

- [ ]  Determine if the version is a **patch** (`#.#.#`), **minor** (`#.#.0`), or **major** (`#.0.0`) version
- [ ]  Branch off master and use the branch name format `release-{{ version }}`:

             git pull origin master
             git checkout -b release-{{ version }} origin/master
Example `> git checkout -b release-0.0.7`

---

### Version the release with `npm`

`npm version` will increment the version number semantically in `package.json` and commit the changes to git. Versions will be tagged on the master branch. See the [`npm publish`](https://docs.npmjs.com/cli/publish) documentation for additional options.

- [ ]  **For prerelease releases:** Run `npm version prerelease --no-tag`.
- [ ]  **For patch releases:** Run `npm version patch --no-tag`.
- [ ]  **For minor releases:** Run `npm version minor --no-tag`.
- [ ]  **For major releases:** Run `npm version major --no-tag`.

This bumps the version number in `package.json` and commits that change. It should echo back the new version number to your terminal command line. `git log` should show that new commit.

---

### Deploy the release

- [ ]  Push the version branch up to GitHub
- [ ]  Merge `release-{{ version }}` back in to the `master` branch
- [ ]  From Master, execute `CODE_GOV_RELATIVE_DIR='/dist/federalist-prod' CODE_GOV_BRANCH='federalist-prod' CODE_GOV_API_KEY='OC457325hyT6DpFm5HBBZ1i8SR6gtp5U2CdqtHZQ' npm run deploy-to-production` to publish `federalist-prod` and deploy to production
- [ ]  Wait for the deployment success message in your terminal
- [ ]  Check that [Federalist](https://federalistapp.18f.gov) deployed the new release's site


---

### Publish the release

- [ ]  Run `npm publish` to release the package to the npm directory
- [ ]  Check that the new release was published to [npm](https://www.npmjs.com/settings/code.gov/packages)

If you get the following error then run `npm login` to authenticate to npm.  

     npm ERR! publish Failed PUT 401  
     npm ERR! code E401  
     npm ERR! You must be logged in to publish packages.

---

### Create the release in GitHub

- [ ]  In [GitHub releases](https://github.com/GSA/code-gov-front-end) select the release draft notes you had previously started or `Draft a new release`
- [ ]  Add the `tag`: `v{{ version }}`
- [ ]  Use `target`: `master`
- [ ]  Add release notes to the body
- [ ]  Have at least one team member review the release notes
- [ ]  Select `Publish release`

---

### Publicize the release

- [ ]  Post a message in the `#code-gov-team` Slack channel linking to the release.
- [ ]  Post a message in the `#code-gov-partners` Slack channel linking to the release. Pin the message to the channel.
- [ ] Post a message to the code@gsa.gov listserv.

---

### Setup the next draft release notes

- [ ]  Click "Draft a new release" from the Releases page
- [ ]  Set the target to master
- [ ]  Add the title [unreleased]
- [ ]  Save draft

---