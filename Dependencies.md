# Dependencies

## Peer Dependencies

Essentially Hub.js is implemented as a core package `@esri/hub-common` and the other packages are plugins for specialized functionality. Therefore most packages have `@esri/hub-common` as a peer dependency. A couple "plugin" packages depend on other "plugin" packages, so those would be included in their `peerDependencies` as well. Finally, Hub.js extends the [ArcGIS REST JS](https://esri.github.io/arcgis-rest-js/) libraries, which means that some of these packages also include some of those packages as peer dependencies.

### Peer Dependency Guidelines

A few general ideas about `peerDepednencies`, they:
- _must_ be managed manually (i.e. they are **not** updated by `npm install` nor are they managed by lerna)
- are how your package declares what _feature(s)_ it depends on in another package, and therefore
- should _always_ point to a minor or major version of a dependency, and
- should _never_ be updated for a patch release of a dependency

For each dependency in a monorepo package's `peerDependencies`:
- the version of the dependency should be the _minimum_ version that satisfies the requirements of the consuming package and it should be specified w/ the _broadest possible range_ (i.e. `^2.15.0`  or  `^4.3.0 || 5.x || 6.x`)
- the version should _always_ end in `.0` (b/c we never update `peerDependencies` for patch releases)
- it's OK if other packages in the monorepo specify a different version of this dependency in their `peerDependencies`  _as long as the ranges are compatible_ (i.e. one package depends on `^2.14.0` and another depends on `^2.17.0`)
- there should be a corresponding entry in `devDependencies`, which specifies a version that satisfies the range specified in `peerDependencies`. This is the version that is actually installed and used in development.
- as long as the version specified in `devDependencies` satisfies the range specified in `peerDependencies` they don't need to match
- the version specified in `devDependencies` _should be the same across all packages in the monorepo_ in order to take advantage of [hoisting](https://github.com/lerna/lerna/blob/3.x/doc/hoist.md).
- the version of a given dependency in _all_ `devDependencies` should be set equal to or greater than the highest version specified in `peerDependencies` of any package w/in the monorepo.

### Managing Peer Dependencies

#### Within the Monorepo

For `peerDependencies` that are within the monorepo, lerna manages the `devDependencies` for us, but it is up to us to manage the `peerDependencies`. Since you don't bump `peerDependencies` for patch releases, we only need to do this for minor releases. Furthermore, we only need to do this when we modify more than one package, and specifically when the new features we add to one package (usually `@esri/hub-common`) are now being used within another package.

**IMPORTANT**: these manual `peerDependency` bumps must be done _during the release_, between the `release:prepare` and `release:publish` steps.

**Example**

Let's say at version `6.9.1` `@esri/hub-content`s specifies `@esri/hub-common@^6.7.0` in `peerDependencies`. Then we add a new function to `@esri/hub-common` that is needed by `@esri/hub-content`. When we cut the `6.10.0` release, we'll need to manually bump the `@esri/hub-content`s `peerDependencies` to `@esri/hub-common@^6.10.0`.

#### Outside the Monorepo

When we need to bump the version of a peer dependency from outside the monorepo, for example from a [ArcGIS REST JS](https://esri.github.io/arcgis-rest-js/) package, we need to do it all manually. There are two scenarios:

1. We are bumping to a patch release for a bug fix
1. We are bumping to a minor release to use newly introduced features

For bug fixes, all we need to do is bump the version of the dependency in _all_ existing `devDependencies` within the monorepo to the new patch version. No changes to the `peerDependencies` are needed.

When bumping to a minor release we need to handle both the `peerDependencies` and `devDependencies`. Typically you'd only be bumping the `peerDependencies` in _one_ package, the one that needs the new function(s) introduced in the major release. Then you would bump the version of the dependency in _all_ existing `devDependencies` within the monorepo to the new minor version.
