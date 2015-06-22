# Recommendations

Follow recommendations in the book [MATLAB Style Guidelines 2.0](http://www.mathworks.se/matlabcentral/fileexchange/46056-matlab-style-guidelines-2-0) by Richard Johnson with the following exceptions:
  * Indent 2 spaces, not 3 or 4. (Reason: cmiv-dira code uses deeply nested loops)
  * Use mixed case function names like computeSinogram, not lower case names like computesinogram. (Reason: Long lower case names are hard to read.)
  * Do not add unit suffix for dimensioned variables and constants like energyKev. Describe units in function documentation. (Reason: A long combination of units makes the variables hard to read.)

# Development model
The cmiv-dira development model uses the "integration-manager" workflow
[Chacon, 2009](http://git-scm.com/book/en/Distributed-Git-Distributed-Workflows#Integration-Manager-Workflow):

1. The project maintainer pushes to their public repository.
2. A contributor clones that repository and makes changes.
3. The contributor pushes to their own public copy.
4. The contributor sends the maintainer an e-mail asking them to pull changes.
5. The maintainer adds the contributor’s repo as a remote and merges locally.
6. The maintainer pushes merged changes to the main repository.

The Git repository on code.google.com uses two [long-running branches](http://git-scm.com/book/en/Git-Branching-Branching-Workflows#Long-Running-Branches):
 * master
 * develop

#References
Chacon Scott, Pro Git (Expert's Voice in Software Development), (http://git-scm.com/book/en/Distributed-Git-Distributed-Workflows#Integration-Manager-Workflow), accessed: 2014-07-10