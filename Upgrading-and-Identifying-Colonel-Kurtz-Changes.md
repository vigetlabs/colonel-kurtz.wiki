## Sending out releases

Before releasing a new version of Colonel Kurtz, we send out a release candidate (ex: `2.18.0-rc2` for release candidate 2). After feedback confirms changes are stable, a full release to the [node package manager](npmjs.org) will be deployed. From there, the latest version of Colonel Kurtz can be integrated.

## How do I upgrade Colonel Kurtz on my project?

Since Colonel Kurtz is deployed on `npm`, the process of updating Colonel Kurtz involves manually setting the version number specified in the project dependencies to the next release. For example, a project on version `2.17.0` may upgrade to `2.18.0` by explicitly bumping that dependency up one minor version (17 to 18). This change will need to be deployed to the production environment before it will take effect.

## How do I determine what version of Colonel Kurtz I have?

The current version of CK is managed using a `package.json` file. This is a configuration file found in the root of your project that includes JavaScript dependencies. When you locate this file, search for "colonel-kurtz" and you should find an entry under "dependencies" within this configuration file.

## How versions work

Colonel Kurtz uses the [semver](https://github.com/npm/node-semver) style of releases. Breaking changes will receive a major release (like from `1.0.0` to `2.0.0`). However for new feature updates or breaking changes to internal APIs (ones only Colonel Kurtz uses), a minor release will occur (like from `2.17.0` to `2.18.0`). Finally, for bug fixes, the third point in the version schema will be incremented. For example if a typo is found or a build setting causes an error the version number `2.17.0` would be bumped to `2.17.1`

## The Release process

1) Send out a release candidate, verify changes
2) Making sure the changelog is up to date
3) Tagging the release in Git (https://github.com/vigetlabs/colonel-kurtz/releases)
4) Deploying the change to the Node Package Manager (npmjs.org)