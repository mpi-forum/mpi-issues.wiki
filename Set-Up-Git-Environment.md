For those using Git and/or GitHub for the first time, here we give a guide for how to set up your local machine to best interact with the MPI Forum and its working groups' repositories. Thanks to the [Open MPI](https://github.com/open-mpi/ompi/wiki/InitialGitSetup) wiki pages for much of this material.

# Git / Github Definitions and Notation

There is a difference between Git and Github:

1. Git is the version control system tool that we use.  You run it on the command line, and/or via an integrated development environment, and/or Git GUI.
1. GitHub (i.e., github.com) is a hosting site for Git repositories.  It contains a lot of features and tools surrounding Git repositories that we find useful for both code development and collaborative document authoring.

## Git Concepts

Git has a concept that is worth defining before going further:

Unlike other version control systems such as Subversion and CVS, git is *distributed*.  Specifically: 

* Subversion and CVS have a single "upstream" repository from which you check out files and then commit changes.
* Git allows you to pull from and push to multiple different remote repositories -- you are not chained to a single upstream repository.  

If you're new to git, this may seem crazy / chaotic.  Take it on faith for the moment: working with multiple upstream repositories can be a genuinely useful thing to do (especially within the context of the MPI Forum and its working groups).

## GitHub Concepts

GitHub has two main concepts that we should define before going further:

1. Repositories.  GitHub repositories are the same thing as git repositories.  For example, you can push and pull from a git repository on your local laptop to the corresponding git repository hosted on github.com.
1. Organizations.  GitHub organizations are groupings of repositories and users.

## GitHub Notation

We have a GitHub organization named `mpi-forum`.  In that `mpi-forum` GitHub organization, we have an `mpi-standard` repository that contains the LaTeX source code for the MPI standard documents.  We have also added a bunch of users to the `mpi-forum` organization, and then given specific permissions to those users to allow them to read, write, and administration its repositories.

The GitHub notation for to absolutely, uniquely specify this repository is `mpi-forum/mpi-standard` (i.e., the `mpi-standard` repo in the `mpi-forum` organization).

# Configuring Git

Add the following to your `~/.gitconfig` file.  Don't forget to change the user name/email!

```inifile
# You need to have name and email values.  If you don't,
# git will use your_local_username@your_local_hostname,
# which is almost certainly not what you want.
[user]
        name = Joe Developer
        email = joe@example.org

######################################################
# The rest of these are optional, but helpful.
######################################################

[color]
        diff = auto
        status = auto
        branch = auto
        ui = auto

# Helps to distinguish between changed and untracked files
[color "status"]
        added = green
        changed = red
        untracked = magenta

# Allows git to create 8-character abbreviated hashes and
# highlight extra whitespace.
[core]
        whitespace = trailing-space,space-before-tab,indent-with-tab
        abbrev = 8

# Allows better view of commits.
[alias]
        graph = log --graph --decorate --abbrev-commit --pretty=oneline
``` 

# Obtaining a GitHub Account

If you don't have a GitHub account (i.e., you're not logged in to Github), sign up at the top of this page by clicking the green sign up button.

Once you've signed up for your account, send an email to Wesley Bland ([@wesbland](https://github.com/wesbland)) or Jeff Squyres ([@jsquyres](https://github.com/jsquyres)).  They will give you read-only access to the source code for the MPI Standard (assuming you accept the simple [rules](https://github.com/mpi-forum/mpi-issues/wiki)). This will also allow you to create new issues and have existing issues be assigned to you.

# Setting Up A New Local Developer Repository

Here we _clone_ the primary MPI Forum repository for the MPI standard document to our local machine.  This gives us a complete local copy of the repository history:

```sh
$ git clone git@github.com:mpi-forum/mpi-standard.git
Cloning into 'mpi-standard'...
remote: Counting objects: 4482, done.
remote: Total 4482 (delta 0), reused 0 (delta 0), pack-reused 4482
Receiving objects: 100% (4482/4482), 64.54 MiB | 1.39 MiB/s, done.
Resolving deltas: 100% (2471/2471), done.
Checking connectivity... done.

# Once you have cloned the repo, cd into the directory to see
# all the files that have been checked out.
$ cd mpi-standard
```

This *clone* operation made a complete copy of the `mpi-standard` repo, and added a *git remote* named `origin` back to the repository.  A *git remote* is simply a little meta data specifying where the upstream repository is -- it allows the `git` command to know where to talk when you push and pull data upstream.

```sh
$ git remote -v
origin    git@github.com:mpi-forum/mpi-standard.git (fetch)
origin    git@github.com:mpi-forum/mpi-standard.git (push)
```

By default, you will now have checked out the current branch of the MPI Standard (3.x as of this writing). You can tell this by running a simple command:

```sh
$ git branch
* mpi-3.x
```

I prefer to have each remote in my working copy have a useful name, so I rename the main MPI Forum remote:

```sh
$ git remote rename origin mpi-standard
$ git remote -v
mpi-standard	git@github.com:mpi-forum/mpi-standard.git (fetch)
mpi-standard	git@github.com:mpi-forum/mpi-standard.git (push)
```

If you participate in working groups in addition to the main MPI Forum, you may want to add a git remote for each working group's git repository, too.  Adding these remotes will allow you to interact with those working group repos in addition to the main MPI Forum git repo.

Below, we show how to add a git remote for the Fault Tolerance Working Group. You can find your working group's git repository from the [main wiki page](https://github.com/mpi-forum/mpi-issues/wiki#overview-of-github-usage).

```sh
# Add a remote for the Fault Tolerance Working group named "ftwg".
# Get the URL for each WG repo that you use from their Github
# organization repo page.
$ git remote add ftwg git@github.com:mpiwg-ft/mpi-standard.git

# Notice that you now have remotes for "ftwg" and "mpi-standard" -- meaning
# that you can push and pull to both of these repos from your clone.
$ git remote -v
ftwg	git@github.com:mpiwg-ft/mpi-standard.git (fetch)
ftwg	git@github.com:mpiwg-ft/mpi-standard.git (push)
mpi-standard	git@github.com:mpi-forum/mpi-standard.git (fetch)
mpi-standard	git@github.com:mpi-forum/mpi-standard.git (push)
```

Once this remote has been added, let's fetch all available data from the `ftwg` remote:

```sh
$ git fetch ftwg
remote: Counting objects: 1615, done.
remote: Total 1615 (delta 169), reused 169 (delta 169), pack-reused 1446
Receiving objects: 100% (1615/1615), 3.35 MiB | 2.88 MiB/s, done.
Resolving deltas: 100% (982/982), completed with 46 local objects.
From github.com:mpiwg-ft/mpi-standard
 * [new branch]        cleanup-errhandlers -> ftwg/cleanup-errhandlers
 * [new branch]        cleanup-free -> ftwg/cleanup-free
 * [new branch]        errors-abort -> ftwg/errors-abort
 * [new branch]        free-advice -> ftwg/free-advice
 * [new branch]        mpi-1.x    -> ftwg/mpi-1.x
 * [new branch]        mpi-2.x    -> ftwg/mpi-2.x
 * [new branch]        mpi-3.x    -> ftwg/mpi-3.x
 * [new branch]        ulfm/ishrink -> ftwg/ulfm/ishrink
 * [new branch]        ulfm/master -> ftwg/ulfm/master
 * [new branch]        ulfm/rma-flushadvice -> ftwg/ulfm/rma-flushadvice
```

Note, too, that you can `git fetch --all`, which will fetch all data from all remotes.

# Fork the MPI Forum mpi-standard repo (on GitHub)

The `mpi-forum/mpi-standard` repo on GitHub (https://github.com/mpi-forum/mpi-standard/) is only available to members of the GitHub `mpi-forum` organization.

Members can create a GitHub *fork* of the `mpi-forum/mpi-standard` repo.

* A *GitHub fork* is essentially a clone of the `mpi-standard` repo hosted at github.com in a GitHub user's personal account.  For example, if user `wesbland` forks the `mpi-forum/mpi-standard` repo, he will end up with a `wesbland/mpi-standard` repo.
* Just like the main `mpi-forum/mpi-standard` repo, the `wesbland/mpi-standard` repo will be private and not viewable by those who are not members of the `mpi-forum` GitHub organization.
* The reason individual MPI Forum members make their own forks is because the MPI Forum repository is only writable by the Editor of the MPI Forum.  As such, MPI Forum members propose new text for the document by pushing git commits containing their proposed changes *to their own fork*, and then creating a GitHub *pull request* back to the main `mpi-forum/mpi-standard` repository (we'll get to the details of how to create a pull request a little later).

Create a fork of `mpi-forum/mpi-standard` via the GitHub web interface by visiting https://github.com/mpi-forum/mpi-standard/fork.

Once the fork is created, you can add that remote in the same way you added the working group remote:

```sh
# Add a remote for the user "wesbland" and call the remote "myfork".
# You should substitute in your own username (and possibly a different
# remote name to your liking).
$ git remote add myfork git@github.com:wesbland/mpi-standard.git

# You can see the new "myfork" remote:
$ git remote -v
ftwg	git@github.com:mpiwg-ft/mpi-standard.git (fetch)
ftwg	git@github.com:mpiwg-ft/mpi-standard.git (push)
mpi-standard	git@github.com:mpi-forum/mpi-standard.git (fetch)
mpi-standard	git@github.com:mpi-forum/mpi-standard.git (push)
myfork	git@github.com:wesbland/mpi-standard.git (fetch)
myfork	git@github.com:wesbland/mpi-standard.git (push)
```

Just like above, let's now download all the data from the new remote we just added:

```sh
# Download data from all the remotes that we have defined.
# Note that there is nothing new to download from "ftwg" and "main"
# in this case.
$ git fetch --all
Fetching ftwg
Fetching main
Fetching myfork
remote: Counting objects: 1615, done.
remote: Total 1615 (delta 169), reused 169 (delta 169), pack-reused 1446
Receiving objects: 100% (1615/1615), 3.35 MiB | 2.88 MiB/s, done.
Resolving deltas: 100% (982/982), completed with 46 local objects.
From github.com:mpiwg-ft/mpi-standard
 * [new branch]        mpi-1.x    -> myfork/mpi-1.x
 * [new branch]        mpi-2.x    -> myfork/mpi-2.x
 * [new branch]        mpi-3.x    -> myfork/mpi-3.x
```

# More Guides
For more guides on how to use Git and GitHub with the MPI Forum, see the pages below:

* [[Creating Simple Pull Request]]
* [[Working Group Example 1]]
* [[Working Group Example 2]]