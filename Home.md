# Welcome

Welcome to the MPI Standard issues repository. 

This repository is public to allow anyone to participate in the MPI Forum by viewing and contributing to issues. The associated source code for the MPI Standard however, is kept private to avoid allowing unofficial copies of the MPI Standard to be easily created (see below for how to request access to this private repository).

# Working Groups

If you're looking for the homes of the various working groups involved in the MPI Forum, here's a list:

* [Collectives Working Group](https://github.com/mpiwg-coll/coll-issues)
* [Fault Tolerance Working Group](https://github.com/mpiwg-ft/ft-issues)
* [Hardware Topology Working Group](https://github.com/mpiwg-hw-topology/hw-topology-issues)
* [Hybrid Working Group](https://github.com/mpiwg-hybrid/hybrid-issues/wiki)
* [Large Count Working Group](https://github.com/mpiwg-large-count/large-count-issues/wiki)
* [Persistence Working Group](https://github.com/mpiwg-persistence/persistence-issues)
* [Point to Point Working Group](https://github.com/mpiwg-p2p/p2p-issues/wiki)
* [RMA Working Group](https://github.com/mpiwg-rma/rma-issues/wiki/RMA-Working-Group-Wiki)
* [Sessions Working Group](https://github.com/mpiwg-sessions/sessions-issues/wiki)
* [Tools Working Group](https://github.com/mpiwg-tools/tools-issues)
* [I/O Working Group](https://github.com/mpiwg-io/io-issues)

# Slack

We have a Slack where people can collaborate on MPI Forum discussions (not meant to replace the mailing lists, but to augment them for those who would like to use them). You can get access to the Slack at [this link](https://join.slack.com/t/mpi-forum/shared_invite/enQtOTU5NjgwOTY4NTY0LTY3MDZjZmI3NWEzZTA0MzAyZWQ3ODE2MGYxZGQ0ZDY0MWRmZTBjNTJjOGM1MTk5MTc4M2MzOTEwYWNmMGUzNzY).

# Getting Started

If you're just getting started with Git, GitHub, and/or the MPI Forum's usage of Git+GitHub, you should probably read the following wiki pages in order.

1. [[Git and GitHub definitions and notation]]
1. [[Overview of the MPI Forum's GitHub usage]]
1. [[Initial Git setup]]
1. [[Initial GitHub setup]]
1. [[Access to the MPI Forum private repository]]
1. [[Clone the main MPI standards document repo]]
1. [[Fork the MPI Forum mpi standard repo (on GitHub)]]

Wesley Bland ([@wesbland](https://github.com/wesbland/)) and Jeff Squyres ([@jsquyres](https://github.com/jsquyres/)) recorded an "MPI Forum Intro to Git and GitHub" Webex session on 2 Nov 2015:

1. Link to the Webex recording ([streaming](https://cisco.webex.com/cisco/ldr.php?RCID=82e2908a8d8b46302ad40db1ec3ffb34) || [download](https://cisco.webex.com/cisco/lsr.php?RCID=de38bed03c3ec07ff864f84a4b4fa140))
1. [Link to the slides](https://docs.google.com/presentation/d/1QREx9kFPITvAeg5SP08QR3E7zJdF5X48g98PMD_azEo/edit?usp=sharing)

# Workflows

* [[Branch Management]]: How the MPI Forum manages its Git branches in the [`mpi-forum/mpi-standard`](https://github.com/mpi-forum/mpi-standard/) repository.

* [[How to file an MPI Forum issue ("ticket")]]: High-level workflow for filing a GitHub issue and corresponding GitHub pull request to add/edit/delete text in an MPI document.
  * **NOTE:** This wiki page focuses on GitHub mechanisms.  Examples of corresponding Git commands for filing a GitHub pull request are described in other wiki pages, below.

* [[Working Group Guidelines]]: Guidelines and suggestions for how Working Groups should interact with their repo and the main MPI Forum repo.
  * **NOTE:** This wiki pages shows two suggested models for Working Groups.  Example git commands for each of the two suggested models are described in other wiki pages, below.

* There are three typical ways to create a GitHub pull request:
  1. [[Creating Simple Pull Request]]: The Git/GitHub process for proposing new text directly into the MPI standard repo (i.e., without going through a Working Group).
  1. [[Working Group Example 1]]: The Git/GitHub process for proposing text the first model for Working Groups (i.e., the Fault Tolerance Working Group (FTWG) repo), and then up into the main MPI Forum repo.
  1. [[Working Group Example 2]]: The Git/GitHub process for proposing text the second model for Working Groups (i.e., the Tools Working Group repo), and then up into the main MPI Forum repo.

# Migration from Subversion / Trac

* [[Timeline for the migration]]
* [[Migrating Working Group wiki pages]]
* [[Migrating old Trac tickets to Github issues]]