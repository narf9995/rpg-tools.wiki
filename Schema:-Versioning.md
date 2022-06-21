Branch and release maintenance for the CARPS project.

## Introduction

This document provides details about CARPS releases.

## Versioning

The CARPS project uses [semantic versioning](http://semver.org/) for all releases.
Semantic versions are comprised of three fields in the form:

```
MAJOR.MINOR.PATCH
```

For examples: `1.0.0`, `1.0.0-rc.5`, and `99.123.77+foo.bar.baz.5`.

Semantic versioning is used since the version number is able to convey clear
information about how a new version relates to the previous version.
For example, semantic versioning can also provide assurances to allow users to know
when they must upgrade compared with when they might want to upgrade:

- When `PATCH` increases, the new release contains important **security fixes**
  and an upgrade is recommended.

  The patch field can contain extra details after the number. Dashes denote pre-release versions. `1.0.0-rc.5` in the example denotes the fifth release candidate for release `1.0.0`. Plus signs denote other details. In our example, `+foo.bar.baz.5` provides additional information regarding release `99.123.77` in the previous example.

- When `MINOR` increases, the new release adds **new features** but *without changing the existing behavior*.

- When `MAJOR` increases, the new release adds **new features, bug fixes, or both** and which *changes the behavior from the previous release* (incompatible with previous releases).


## Release Strategy

Any new features added since the last release will be available in the next minor release. These will include bug fixes as well. 
To facilitate a stable user environment, CARPS provides stable branch-based releases and a master branch release.

## Stable branch patch criteria

No new features should be introduced to stable branches. This is intended to limit risk to users, providing only bug and security fixes.

## Branch Management
CARPS will maintain two stable release branches in addition to the master branch.
Once a new MAJOR or MINOR release is created from master, a new stable branch is created for the prior MAJOR or MINOR release and the older stable branch is no longer maintained. 
It is recommended to use the latest stable branch available.

A couple of examples follow to help clarify this process.

### New bug fix introduced

A bug fix is submitted against the runtime which does not introduce new inter-component dependencies.
This fix is applied to both the master and stable branches, and there is no need to create a new stable branch.

| Branch | Original version | New version |
|--|--|--|
| `master` | `1.3.0-rc0` | `1.3.0-rc1` |
| `stable-1.2` | `1.2.0` | `1.2.1` |
| `stable-1.1` | `1.1.2` | `1.1.3` |


### New release made feature or change adding new inter-component dependency

A new feature is introduced, which adds a new inter-component dependency. 
In this case a new stable branch is created (stable-1.3) starting from master and the older stable branch (stable-1.1) is dropped from maintenance.


| Branch | Original version | New version |
|--|--|--|
| `master` | `1.3.0-rc1` | `1.3.0` |
| `stable-1.3` | N/A| `1.3.0` |
| `stable-1.2` | `1.2.1` | `1.2.2` |
| `stable-1.1` | `1.1.3` | (unmaintained) |

Note, the stable-1.1 branch will still exist with tag 1.1.3, but under current plans it is not maintained further. 
The next tag applied to master will be 1.4.0-alpha0. 
We would then create a couple of alpha releases gathering features targeted for that particular release (in this case 1.4.0), followed by a release candidate. 
The release candidate marks a feature freeze.
A new stable branch is created for the release candidate. 
Only bug fixes and any security issues are added to the branch going forward until release 1.4.0 is made.

## Backporting Process

Development that occurs against the master branch and applicable code commits should also be submitted
against the stable branches. Some guidelines for this process follow::
  1. Only bug and security fixes which do not introduce inter-component dependencies are candidates for stable branches. These PRs should be marked with "bug" in GitHub.
  2. Once a PR is created against master which meets requirement of (1), a comparable one should also be submitted against the stable branches. It is the responsibility of the submitter to apply their pull request against stable, and it is the responsibility of the reviewers to help identify stable-candidate pull requests.

## Release Management

### Patch releases

Releases are available when they are done. There is no schedule to releases as this project has only 1 active maintainer currently.

These patch releases are made for both stable branches, and a "release candidate"
for the next `MAJOR` or `MINOR` is created from master. If there are no changes across all the repositories, no
release is created and an announcement is made on the developer mailing list to highlight this.
If a release is being made, each repository is tagged for this release, regardless of whether changes are introduced.

If there is urgent need for a fix, a patch release will be made as soon as possible.

## Major releases

###  Frequency
Major releases are less frequent in order to provide a more stable baseline for users.

### Compatibility
As stated in the versioning section, CARPS promises no compatibility between Major releases (although some may exist).
CARPS will try to insure external data & modules will be compatible by using YAML & other such standards, but due to the current teams lack of knowledge on the topic, makes no guarantee whether that goal will be achieved.

## Minor releases

###  Frequency
Minor releases will be more frequent.
Especially in early development.
This may change slightly or develop a regular cadence as development shifts from initial creation to bug fixing, adding features, & responding to community feedback

### Compatibility
CARPS aims to provide compatibility between components that are within one Minor release of each other.
