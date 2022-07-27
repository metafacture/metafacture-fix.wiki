# Releasing

It's good habit to use semantic versioning in release numbers `A`.`B`.`C`, i.e. increase `A` when it's a major release breaking backward compatibility; increase `B` when it got new features; increase `C` indicating bug fixes. A suffix like `rcN` (where `N` is a number) indicates a release candidate (`rc`).

## Making a release

1. Remove `-SNAPSHOT` version suffix in `build.gradle`, commit ("Publish <VERSION> from master branch") and tag (`git tag <VERSION>`)
1. Create runner distribution: `./gradlew metafacture-runner:distZip`
1. [Publish](https://github.com/metafacture/metafacture-fix/blob/master/.github/workflows/publish.yml): `git switch publish && git merge --ff-only master && git push origin publish && git switch master`
1. Increment version number, append `-SNAPSHOT` version suffix in `build.gradle` and commit ("Move version to <VERSION+1>-SNAPSHOT after <VERSION> release")
1. Push: `git push --tags origin master`
1. [Create release from tag](https://github.com/metafacture/metafacture-fix/tags), attach runner distribution