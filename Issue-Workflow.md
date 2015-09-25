# MPI Forum Workflow Guidelines for New Issues #

The usual workflow of an issue (formerly a ticket) in the MPI Forum is to be discussed first in a working group and then presented to the full forum for consideration. Similarly, when creating an issue in the MPI Forum repository, issues should usually come first through a working group. There are times where a minor ticket can be proposed by an individual for simplicity, but generally it is a good idea to have the working groups vet ideas first.

Working groups have their own repositories which are forked from the main source code repository. To request access to these repositories in order to write a text change, contact the chair of the appropriate working group. If a repository isn't yet set up, contact Wesley Bland or Jeff Squyres to help set things up.

When an issue is ready to be presented to the full forum, a representative of the working group should begin the process of presenting the issue according to the guidelines below:

1. Open an issue describing the errata, enhancement, or proposal in detail including background motivation and impact on implementations.
    * Follow the instructions on the issue creation page describing how to use the component, milestone, and version fields appropriately.
1. Push a branch to the working group repository (or private user's repository if presenting an issue without using a working group).
    * Use the working group repository as a sandbox to make any changes or corrections before presenting the pull request to the forum as a whole.
1. Open a pull request to merge the branch from the repository which contains the new branch to the appropriate branch in the main repository.
    * There will be separate branches for each major version of the MPI Standard. The pull request should target the appropriate version for the issue. Guidance on this can be found in the [[Branch Management]] wiki page.
    * This can be accomplished by navigating to the branch in the private or working group repository and clicking "Create Pull Request". The "base fork" box should indicate the `mpi-standard` repository and the "base" box should indicated the desired branch (`mpi-3.x` for MPI-3 based tickets). The "head fork" box should indicate the repository containing the new branch and the "compare" box should indicated the desired branch.
    * The title and description of the pull request can be a shortened version of the description as it will largely duplicate the text in the issue itself.
    * The author should reduce the number of commits in the branch to no more than one patch per issue. If the original branch used more than one commit, use an interactive [`git rebase`](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History) to squash down to fewer commits. This helps to simplify the review process.
        * Remember that the MPI Forum no longer uses LaTeX markup within the official document itself, which means that pull requests should also not include such macros. It might be helpful to include this markup in internal versions of the document to assist reading, but it must be removed in the official pull request.
    * Before the pull request can be completed, it must be reviewed by at least one member of each chapter committee from the chapters which the pull request changes.
         * The reviewers should check the pull request for a correct implementation of the ticket, not the validity of the ticket itself. This review is to ensure the correctness of the patch. Please do not abuse it to inject editorial control.
1. In the description of the issue, the pull request should be referenced by using `mpi-forum/mpi-standard#<issue number>` on the pull request, the appropriate issue should be referenced by using the text `Closes <source organization>/<source repository>#<issue number>`.
    * This will allow GitHub to add internal links to make it easy for people to navigate between issues and pull requests and will also automatically close the issue if/when the pull request is merged into the main document.
1. After the issue has completed its reading and before the two week deadline for the first vote, the reviews of the pull request should be completed.
    * Reviewers can indicate their approval on the pull request commenting on the pull request directly.
    * If the author needs to make a change to the pull request, update the original branch which is being used as the source for the pull request and the pull request itself will automatically be updated to use the new commits.
1. After the issue has passed the second vote, the MPI Standard Document Editor can merge the pull request by clicking the `Merge Pull Request` button.
    * This will automatically merge the branch associated with the pull request with the most recent version of the branch which the pull request is targeting.
    * If the pull request's branch has deviated from the original branch, the original author and/or chapter committees may need to review any conflicts and update the pull request.
1. If the appropriate text was used in the description of the pull request, both the issue and the pull request should now be closed and merged into the main repository for the appropriate version of the MPI Standard.