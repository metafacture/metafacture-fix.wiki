# Releasing

It's good habit to use semantic versioning in release numbers `A`.`B`.`C`, i.e. increase `A` when it's a major release breaking backward compatibility; increase `B` when it got new features; increase `C` indicating bug fixes. A suffix like `rcN` (where `N` is a number) indicates a release candidate (`rc`).

## Making a release(-candidate)

1. Remove `-SNAPSHOT` version suffix in `build.gradle`. Bump version of `metafacture`.
1. `git add build.gradle; git commit`. Message "Publish $VERSION from master branch")
1. `git tag -s $VERSION`. Message `Release $VERSION`.
1. Create runner distribution: `./gradlew distZip`
1. [Only for publishing release candidates (?! Oherwise a "Received status code 409 from server: Conflict" appears):](https://github.com/metafacture/metafacture-fix/blob/master/.github/workflows/publish.yml): `git branch -D  publish; git co -b publish && git merge --ff-only master && git push origin publish && git switch master`
1. Increment version number, append `-SNAPSHOT` version suffix in `build.gradle`, commit ("Move version to A.B.C+1-SNAPSHOT after A.B.C release") and push to master
1. Push tags: `git push --tags origin master`
1. [Only for a full release: create release from tag](https://github.com/metafacture/metafacture-fix/tags), attach runner distribution

## Update flux-commands
Download the latest runner: https://github.com/metafacture/metafacture-fix/releases .
Unzip the downloaded metafix-runner distribution. Run the runner in the proper directory without arguments:`./metafix-runner/build/distributions/metafix-runner-1.0.0/bin/metafix-runner` (note that the links will only generated if the git repo [metafacture-documentation](https://github.com/metafacture/metafacture-documentation) is checked out and the file `linksAndExamples.tsv` is accessible via `../linksAndExamples.tsv`).   
Modify the generated output (i.e. the header) and commit it to http://metafacture.github.io/metafacture-documentation/docs/flux/flux-commands.html.

## Inform customers
Update: [blog](https://blog.metafacture.org/); [mail](https://lists.dnb.de/pipermail/metafacture/); [mastodon](https://openbiblio.social/@metafacture)
