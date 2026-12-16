# Building and releasing

The `@neetohq/neeto-cist` package gets published to NPM when we
merge a PR with `patch`, `minor` or `major` label to the `main` branch. The
`patch` label is used for bug fixes, `minor` label is used for new features and
`major` label is used for breaking changes. NeetoCI runs the `bump_version`
pipeline on `main`. It builds and publishes the package, then raises an
automated `Bump version` PR that updates the version in `package.json`.

If a PR was merged without a label, add the label and run the `bump_version`
pipeline again in NeetoCI, or publish the package manually.

Please note that before publishing the package, you need to verify the
functionality in some of the neeto web-apps locally using `yalc` package
manager. The usage of yalc is explained in this video:
https://youtu.be/F4zZFnrNTq8

Type declaration files are written & kept in `typeTemplates` folder. The
`jsdoc-builder` script will take these declaration files, add jsdoc comments and
copy it to the root folder. The root declaration files will be exported along
with the package. The jsdoc script will be run automatically whenever the
package is build.
