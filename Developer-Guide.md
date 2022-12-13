This page contains a guide for developers and contributors to Asteroid Institute software and documentation.

## Overview
Asteroid Institute-sponsored codes live in the https://github.com/B612-Asteroid-Institute organization. They're generally publicly available and open source.

If you're a core developer on an AI-sponsored project, you should already be a member of the GitHub organization. That allows you to create repositories, and add commits to them. If you're not a core contributor but are interested in contributing, you can fork the repository and send us a pull request.

## Code Formatting Standards

Asteroid Institute using several linting and formatting tools for its Python projects. In order to format your contributions correctly, you will want to have the following libraries installed:

```
black
isort
flake8
```

Most libraries will install these using the optional `[tests]` selector when installing the package in question. E.g.

```
pip install .[tests]
```

You can set up your editor to run these tools as you save files or make git commits. For automatic formatting, run:

```
black --preview .
isort .
```

Linting checks are done automatically against your pull requests. You can check for errors there and then resubmit.



## Developing New Features

For core developers, we use a *shared repository model*: all developers should clone the needed repositories from https://github.com/B612-Asteroid-Institute, rather than forking them to their own accounts.

We use the [GitHub flow](https://help.github.com/articles/github-flow/) branching model. That means that all new features, bug fixes, everything, should be developed on branches. The general workflow is:
* Create a new branch, with a descriptive name (for example: `feature/openorb-integration-layer` or `bugfix/output-format-error`
* Write code, make commits. Try to follow the best practices when making commits (see below for more).
* When your feature (or bugfix) is ready, open a [pull request](https://help.github.com/articles/about-pull-requests/).
* Assign someone in the team to review it. They will check the code passes coding standards, has unit tests, has documentation, doesn't have any obvious bugs, and generally looks OK.
* When the code passes review, merge it to master.

For more details, see the [GitHub flow](https://help.github.com/articles/github-flow/) guide.

## Best Practices when Committing

### Commits should represent discrete logical changes to the code

OpenStack has an [excellent discussion of commit best practices](https://wiki.openstack.org/wiki/GitCommitMessages#Structural_split_of_changes); this is recommended reading! We summarize it here:

Commits should be organized into discrete, self-contained units of change. A good rule-of-thumb is that if your commit *summary* message needs to contain the word 'and,' there are too many things happening in that commit.

### Writing good commit messages

We follow standard conventions for Git commit messages, which consist of a short summary line followed by body of discussion. Read Tim Pope's blog post about [commit message formatting](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html).

## Testing and Documentation

All new features must come with [pytest-runnable unit tests](https://docs.pytest.org/en/latest/).

New or modified functions, classes, etc. need to be accurately documented. We use the [Google docstring format](https://stackoverflow.com/questions/3898572/what-is-the-standard-python-docstring-format) convention.

High-level / end-user documentation must be updated to reflect new features. We use [Sphinx](http://www.sphinx-doc.org/en/stable/) for high-level documentation.

When reviewing the code, the reviewers will check that unit tests and documentation exist and are complete.

## Code Reviews

We review work before it is merged to ensure that code is maintainable and usable by someone other than the author.

- Is the code well commented, structured for clarity, and consistent with Asteroid Institute's code style?
- Is there adequate unit test coverage for the code?
- Is the documentation augmented or updated to be consistent with the code changes?
- Are the Git commits well organized and well annotated to help future developers understand the code development?

We use GitHub's code review tools. See [their documentation](https://github.com/features/code-review) for more details.

Ideally the code review *should not be a design review.* Before serious coding effort is committed to a feature (if it's a major feature), try to get an informal design review by proposing it on a GitHub issue, and discussing it there. For really, really, major things, chat with the team members on a telecon.

## Merging to master

Once the ticket is reviewed, the developer can go ahead and merge the branch into master. It's fine to just hit the 'big green button' on GitHub at this time. If you want to, you can clean up your history before that (see the Appendix), but it's not required.

After the ticket is merged, **delete** it from (GitHub will offer it to you).

# Advanced topics

## Keeping the history clean

We recommend that you organize commits, improve commit messages, and ensure that your work is made against the latest commits on `master` with an [interactive rebase](https://help.github.com/articles/about-git-rebase/).
A common pattern is:

```bash

   git checkout master
   git pull
   git checkout feature/foo
   git rebase -i master
   # interactive rebase -- follow the on-screen instructions
   git push --force
```

### Rebase commits from code reviews rather than having 'review feedback' commits

Code review typically result in additional commits that address code style, documentation and implementation issues.
Authors should rebase (i.e., ``git rebase -i master``) their ticket branch to squash the post-review fixes to the pre-review commits. The end-goal is that a pull request, when merged, should have a coherent development story and look as if the code was written correctly the first time.

# Acknowledgements

This guide has been based on the LSST Developer Guide, http://developer.lsst.io.
