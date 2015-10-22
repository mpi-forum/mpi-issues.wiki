Each MPI Forum working group has its own Github organization and repository(ies):

* [Fault Tolerance Working Group](https://github.com/mpiwg-ft)
* [Hybrid Working Group](https://github.com/mpiwg-hybrid)
* [Large Count Working Group](https://github.com/mpiwg-large-count)
* [Point to Point Working Group](https://github.com/mpiwg-p2p)
* [RMA Working Group](https://github.com/mpiwg-rma)
* [Tools Working Group](https://github.com/mpiwg-tools)

The idea is that each working group does work in their own organization, and then:

1. Files a public issue against against the public [`mpi-forum/mpi-issues`](https://github.com/mpi-forum/mpi-issues) repository.
1. Files a corresponding private pull request (since it contains LaTeX document source code) against the private [`mpi-forum/mpi-standard`](https://github.com/mpi-forum/mpi-standard) repository (or other relevant private document repo).

It looks like this:

![Overview of MPI Forum github usage](https://raw.githubusercontent.com/wiki/mpi-forum/mpi-issues/attachments/general-mpi-forum-github-scheme.png)