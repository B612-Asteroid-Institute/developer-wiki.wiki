# Asteroid Institute Development Workflow with Git and GitHub

This page describes our procedures for collaborating on Asteroid Institute software and documentation with [Git](http://git-scm.org) and [GitHub](https://github.com).

1. Configuring Git for DM development.
3. Asteroid Institute GitHub organization.
4. Policies for naming and using Git branches.
5. Preparing code for review.
6. Reviewing and merging code <workflow-code-review>

In appendices, we suggest some *best practices* for maximizing the usefulness of our Git development history:

- Commit organization best practices <git-commit-organization-best-practices>.
- Commit message best practices <git-commit-message-best-practices>.

## Git & GitHub Setup

You need to install Git version 1.8.2, or later, to work with our data repositories.

If you're using a Mac, you probably have `git` already (if not, install XCode from the app store).

If you're using Windows, download a version from http://git-scm.com

## Asteroid Institute GitHub Organization and Teams

Asteroid Institute's Git repositories are available in the https://github.com/B612-Asteroid-Institute organization. Most Asteroid Institute source code will be publicly available and open source.

If you're a core AI developer, you should already be a member of the organization. That allows you to create repositories, and add commits to them

## Developing New Features

For core developers, we use a *shared repository model*: all developers should clone the needed repositories from `https://github.com/B612-Asteroid-Institute`, rather than forking them to their own accounts.

We use the [GitHub flow](https://help.github.com/articles/github-flow/) branching model. That means that all new features, bug fixes, everything, should be developed on branches.

The general workflow is:
* Create a new branch, with a descriptive name (for example: `feature/openorb-integration-layer` or `bugfix/output-format-error`
* Write code, make commits
* When your feature (or bugfix) is ready, open a pull request.
* Assign someone in the team to review it. They will check the code passes coding standards, has unit tests, has documentation, doesn't have any obvious bugs, and generally looks OK.
* When the code passes review, merge it to master.

The master branch
-----------------

`master` is the main integration branch for our repositories. The master branch should always be stable and deployable.
In some circumstances, a `release` integration branch may be used by the release manager (details TBD). Development is not done directly on the `master` branch, but instead on feature and issue branches, as described above.

Documentation edits and additions are the only scenarios where working directly on ``master`` and by-passing the code review process is permitted. In most cases, documentation writing benefits from peer editing (code review) and *can* be done on a ticket branch.

The Git history of `master` **must never be re-written** with force pushes.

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

## Code Review and Merging Process

### The scope and purpose of code review

We review work before it is merged to ensure that code is maintainable and usable by someone other than the author.

- Is the code well commented, structured for clarity, and consistent with Asteroid Institute's code style?
- Is there adequate unit test coverage for the code?
- Is the documentation augmented or updated to be consistent with the code changes?
- Are the Git commits well organized and well annotated to help future developers understand the code development?

Code reviews should also address whether the code fulfills design and performance requirements.

Ideally the code review *should not be a design review.* Before serious coding effort is committed to a feature (if it's a major feature), try to get an informal design review by proposing it on a GitHub issue, and discussing it there. For really, really, major things, chat with the team members on a telecon.

## Effective code reviews

Code review discussion should happen on the GitHub pull request, with the reviewer giving a discussion summary and conclusive thumbs-up.

For larger reviews, reviewers may want to use GitHub's `Start a review`. This mode lets the reviewer queue multiple comments that are only sent once the review is submitted. Note that GitHub allows a reviewer to classify a code review: "Comment," "Approve," or "Request changes." See [here](https://help.github.com/articles/reviewing-proposed-changes-in-a-pull-request/) for more details.

Reviewers should use GitHub's [line comments](https://help.github.com/articles/commenting-on-a-pull-request/#adding-line-comments-to-a-pull-request) to discuss specific pieces of code. As line comments are addressed, the developer may use GitHub's [emoji reactions](https://help.github.com/articles/about-discussions-in-issues-and-pull-requests/) to indicate that the work is done (the "👍" works well). Responding to each line comment isn't required, but it can help a developer track progress in addressing comments. We discourage replies that merely say "Done" since *text* replies generate email traffic; emoji reactions aren't emailed. Of course, use text replies if a discussion is required.

Another effective way to track progress towards addressing general review comments is with [Markdown task lists](https://help.github.com/articles/about-task-lists/).

## Resolving a review

Code reviews are a collaborative check-and-improve process. Reviewers do not hold absolute authority, nor can developers ignore the reviewer's suggestions. The aim is to discuss, iterate, and improve the pull request until the work is ready to be deployed on `master`.

If the review becomes stuck on a design decision, that aspect of the review can be discussed on Slack to seek team-wide consensus. If an issue is outside the ticket's scope, the reviewer should file a new ticket.

Note that in many cases the reviewer will mark a ticket as **Reviewed** before seeing the requested changes implemented.
This convention is used when the review comments are non-controversial; the developer can simply implement the necessary changes and self-merge. The reviewer does not need to be consulted for final approval in this case.

## Resolving with multiple reviewers

If there are multiple reviewers, our convention is that each review removes their name from the Reviewers list to indicate sign-off; the final reviewer switches the status to **Reviewed.** This indicates the ticket is ready to be merged.

## Merging

Putting a ticket in a **Reviewed** state gives the developer the go-ahead to merge the branch.
If it has not been done already, the developer should rebase the ticket branch against the latest master.
During this rebase, we recommend squashing any fixup commits into the main commit implementing that feature.
Git commit history should not record the iterative improvements from code review.

```bash
   git checkout master
   git pull  # Sanity check; rebase ticket if master was updated.
   git merge --no-ff tickets/DM-NNNN
   git push
```
or, you (if you're happy with what the history looks like), you can push the big green button on GitHub to merge to master.

After the ticket is merged, **delete** it from (GitHub will offer it to you).

## Commit Organization Best Practices

### Commits should represent discrete logical changes to the code

OpenStack has an [excellent discussion of commit best practices] (https://wiki.openstack.org/wiki/GitCommitMessages#Structural_split_of_changes>); this is recommended reading for all Asteroid Institute developers. This section summarizes those recommendations.

Commits on a ticket branch should be organized into discrete, self-contained units of change.
In general, we encourage you to err on the side of more granular commits; squashing a pull request into a single commit is an anti-pattern.
A good rule-of-thumb is that if your commit *summary* message needs to contain the word 'and,' there are too many things happening in that commit.

Associating commits to a single logical change makes debugging and code audits easier:

- Git bisect is more effective for zeroing in on the change that introduced a regression.
- Git blame is more helpful for explaining why a change was made.
- Better commit organization guides reviewers through your pull request, making for more effective code reviews.
- A bad commit can more easily be reverted later with fewer side-effects.

Some edits serve only to fix white space or code style issues in existing code.
Those whitespace and style fixes should be made in separate commits from new development.
Usually it makes sense to fix whitespace and style issues in code *before* embarking on new development (or rebase those fixes to the beginning of your ticket branch).

### Rebase commits from code reviews rather than having 'review feedback' commits

Code review will result in additional commits that address code style, documentation and implementation issues.
Authors should rebase (i.e., ``git rebase -i master``) their ticket branch to squash the post-review fixes to the pre-review commits.
The end-goal is that a pull request, when merged, should have a coherent development story and look as if the code was written correctly the first time.

There is *no need* to retain post-review commits in order to preserve code review discussions.
So long as comments are made in the 'Conversation' and 'Files changed' tabs of the pull request GitHub will preserve that content.  

## Commit Message Best Practices

Generally you should write your commit messages in an editor, not at the prompt.
Reserve the `git commit -m "messsage"` pattern for 'work in progress' commits that will be rebased before code review.

We follow standard conventions for Git commit messages, which consist of a short summary line followed by body of discussion.
Tim Pope wrote about [commit message formatting](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html).

### Writing commit summary lines

**Messages start with a single-line summary of 50 characters or less**.
Consider 50 characters as a hard limit; your summary will be truncated in the  GitHub UI otherwise.
Write the message in the **imperative** tense, not the past tense.
For example, "Add feature ..." and "Fix issue ..." rather than "Added feature..." and "Fixed feature...."
Ensure the summary line contains the right keywords so that someone examining [a commit listing](https://github.com/lsst/afw/commits/master) can understand what parts of the codebase are being changed.
For example, it is useful to prefix the commit summary with the area of code being addressed.

### Writing commit message body content

**The message body should be wrapped at 72 character line lengths**, and contain lists or paragraphs that explain the code changes. 
The commit message body describes:

- A short summary of what the original issue was; the reader shouldn't have to look at the GitHub issue to broadly understand what prompted the code change.
- What the changes actually are and why they were made.
- What the limitations of the code are. This is especially useful for future debugging.

Git commit messages *are not* used to document the code and tell the reader how to use it.
Documentation belongs in code comments, docstrings and documentation files.

If the commit is trivial, a multi-line commit message may not be necessary.
Conversely, a long message might suggest that the commit should be split.
The code reviewer is responsible for giving feedback on the adequacy of commit messages.

The OpenStack docs have [excellent thoughts on writing great commit messages](https://wiki.openstack.org/wiki/GitCommitMessages#Information_in_commit_messages)
