# Contribution Guidelines

## Style

We will follow [Google's style conventions](http://checkstyle.sourceforge.net/google_style.html). The `make style` command on the Make utility is meant to facilitate the use of good style. Before pushing your code, always run `make style` first! Some other guidelines to keep in mind:

* Always use an access modifier (`public`, `protected`, or `private`). Use the most restrictive access modifier possible.
* Whenever sensible, alphabetize methods and variables to find them more easily.

## Testing

We now have JUnit tests that can be run using the command `make test`. Please run this command and ensure that the unit tests pass, and run the game manually to ensure that your changes are working as intended.

If a problem is detected during compilation time or is caught by one of the unit tests, then simply fix your errors. However, if a problem is detected that is not caught at either of the two stages, then you should write another unit test that would catch the problem in the future.

## Git Practices

Starting from release 2.0.0, we will abide by the following Git guidelines. The most important rule is, of course, **never push directly to the master branch**.

### Versioning

The format of the version numbers is `<release>.<feature>.<patch>`. In summary,

* A **release** is a group of features. At the start of each development cycle, a list of features will be agreed upon for the following release. Once each feature in the list is finished, then the entire update will be released at once, and the release number will be incremented. _Historical Note_: Version 1.0.0 is the text-based pilot of the game, while version 2.0.0 is the first official release.

* A **feature** is an extra addition to gameplay, which can include new content, new locations, etc. Features also include backend developments, such as a change to the database system. Essentially, anything that is not a bug fix or minor reorganization of the code is a feature.

* A **patch** is a bug fix or minor change (e.g. adding a getter method to an existing class).

### Feature Branches and Pull Requests

* Never merge a branch immediately into `master`. Always create a pull request (PR) instead.

* All branches will start with the version number, followed by a hyphen, and ending with a short, descriptive name for the change. Use hyphens in branch names, not underscores.

* At the start of a development cycle, one release branch will be created from `master`. All subsequent development on the release will start by branching off of the release branch. This will be the feature branch; when the feature branch is ready, create a PR (pointing at the _release branch_, not `master`). When the PR is ready to be merged, then the PR is merged into the release branch. In this way, the release branch will accumulate commits until it contains all of the release goals, and then the release branch will be merged into `master`.

If at any point you observe a bug in the code:

1. If the bug occurs in the feature branch you were working on, then simply make another commit and push to the feature branch. No need to create another branch for the fix.

2. If the bug occurs in a feature branch that someone else is working on, then branch out and create a patch branch with the fix. Then, create a PR pointed at the feature branch. The goal is to ensure that only one person is working on each feature branch.

3. If the bug is on the release branch, then branch out from the release branch and create a patch branch, which is pointed at the release branch.

* If the release branch is updated while you are developing your feature, make sure to `rebase` (do not merge). This is covered in the example below.

### Detailed Workflow Example

Suppose we are on release 3.0.0. Then, a PR with the initial branch `3.0.0-music-box` is created (pointed at `master`). The PR will not be merged until all of the release features are ready.

You now decide to work on a piece of logic which deals with the new music box screen. First, checkout the release branch.

    $ git fetch origin 3.0.0-music-box
    $ git checkout 3.0.0-music-box

Alternatively, if you already have the `3.0.0-music-box` branch on your local machine:

    $ git checkout 3.0.0-music-box
    $ git pull

Next, create your feature branch.

    $ git checkout -b 3.1.0-music-box-screen
    $ git push -u origin 3.1.0-music-box-screen

The `-u` flag sets the upstream branch. Once the upstream branch is set, you can simply use `git push`. Continue your development, accumulating commits. Uh oh, you notice that someone else was developing a feature `3.1.0-music-box-loader` and the change was merged into the feature branch before yours! No problem: The first step is to `rebase` so that your changes will appear on top of the `3.1.0-music-box-loader` changes.

    $ git checkout 3.0.0-music-box
    $ git pull
    $ git checkout 3.1.0-music-box-screen
    $ git rebase -i master

This will start an interactive rebase session. Type in `:q` to start the rebase. You may encounter merge conflicts along the way; it is your responsibility to fix them. When the rebase is complete, you may now create a branch with version 3.2.0 (notice that the feature version was incremented).

    $ git push -u origin 3.1.0-music-box-screen:3.2.0-music-box-screen

The syntax for this command is `<local-branch>:<remote-branch>`, i.e. you are pushing your local branch `3.1.0-music-screen` to the remote branch `3.2.0-music-screen`.

Now, create a PR pointing toward `3.0.0-music-box` (there should be no merge conflicts!). When your PR is ready to be merged, then the release branch will simply perform a fast-forward merge to your feature branch. Nice!

### Pull Request Review

Each PR must have at least one reviewer, who looks through all of the code changes. For most changes, the PR reviewer need only look at the code itself, trusting that the author has tested the changes in the game. However, for major changes, the PR reviewer should also pull down the branch and test the new features before approval.

### Issues

GitHub issues follow the naming convention `<importance>/<name>`, where `importance` is either `release`, `feature`, or `patch`, and `name` is a short descriptive explanation of the issue.

* At the start of a development cycle, one `release` issue is created which contains the release goals; this issue acts as a checklist to indicate progress, as well as a centralized discussion area of the release itself.

* Unlike `release` issues, a `feature` issue is **not** created for each feature branch. Instead, a `feature` issue is used to store suggestions for improvements to be carried out in future releases. Example: I open an issue `feature/better-cooldown`, and the body of the issue describes the potential improvements.

* A `patch` issue should ideally never be used. Unfortunately, bad code slips through the cracks, even after review, and can sometimes propagate to `master`. If so, a `patch` issue should be created and addressed immediately. **Note**: This is the only time other than releases that a PR should be created directly toward `master`.