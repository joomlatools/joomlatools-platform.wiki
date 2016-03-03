# Preparing a new release

1. Make sure all related tickets are linked to the correct [milestone](https://github.com/joomlatools/joomlatools-platform/milestones) and all feature branches are merged to develop.
1. Create a ticket to prepare the release ([example](https://github.com/joomlatools/joomlatools-platform/issues/237))
1. Update the base MySQL [dump files](https://github.com/joomlatools/joomlatools-platform/tree/master/install/mysql). Before you do, make sure all migrations are applied (run `php vendor/bin/phinx migrate` to apply them all at once)!
1. Update the [COPYRIGHT.md](https://github.com/joomlatools/joomlatools-platform/blob/master/COPYRIGHT.md) file to include any new authors. (You can use a tool like [git-extras](https://github.com/tj/git-extras/blob/master/Commands.md#git-authors) to get the list)
1. Update the [CHANGELOG](https://github.com/joomlatools/joomlatools-platform/blob/master/CHANGELOG.md)
1. Create a PR to merge develop into master referencing the ticket to prepare the release.
1. Close the ticket and announce the new release!