# Welcome

Welcome to the MPI Standard issues repository. This repository is public to allow anyone to participate in the MPI Forum by viewing and contributing to issues. The associated source code for the MPI Standard however, is kept private to avoid allowing unofficial copies of the MPI Standard to be easily created. 

Access to that repository will be freely granted to anyone willing to agree to these requirements:

  1. The source code of the MPI Standard must always be kept in a private repository. Github will enforce that this remains true for Github hosted repositories, but this must also be true for unofficial repositories hosted elsewhere (Bitbucket, GitLab, local repositories, etc.).

  1. All publicly available compiled versions of the MPI Standard must include the watermarks indicating that it is a draft version of the MPI Standard and not an official version.

  1. Anyone requesting access to the source code must have an account on GitHub to more easily access management.

These requirements are not meant to be exclusionary, only to prevent unofficial versions of the MPI Standard from being created and causing confusion for users.

To get access to the private source repository, send an email to Wesley Bland ([@wesbland](https://github.com/wesbland)) or Jeff Squyres ([@jsquyres](https://github.com/jsquyres)).

# Overview of Github usage

Each MPI Forum working group has its own Github organization and repository(ies):

* [Fault Tolerance Working Group](https://github.com/mpiwg-ft)
* [Hybrid Working Group](https://github.com/mpiwg-hybrid)
* [Point to Point Working Group](https://github.com/mpiwg-p2p)
* [RMA Working Group](https://github.com/mpiwg-rma)
* [Tools Working Group](https://github.com/mpiwg-tools)

The idea is that each working group does work in their own organization, and then:

1. Files a public issue against against [mpi-forum/mpi-issues](https://github.com/mpi-forum/mpi-issues)
1. Files a corresponding private pull request (since it contains document source code) against [mpi-forum/mpi-standard](https://github.com/mpi-forum/mpi-standard) (or other relevant private document repo)

![Overview of MPI Forum github usage](https://raw.githubusercontent.com/wiki/mpi-forum/mpi-issues/attachments/general-mpi-forum-github-scheme.png)

Details for specific workflows are described below.

# Workflows

* [[Issue Workflow]]
* [[Branch Management]]
* [[Working Group Guidelines]]

# Migration from SVN / Trac

* [[Timeline for the migration]]
* [[Migrating Working Group wiki pages]]
* [[Migrating old Trac tickets to Github issues]]

# Git Guides

* [[Set Up Git Environment]]
* [[Creating Simple Pull Request]]
* [[Working Group Example #1]]
* [[Working Group Example #2]]