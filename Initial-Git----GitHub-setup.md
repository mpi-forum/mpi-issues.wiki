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