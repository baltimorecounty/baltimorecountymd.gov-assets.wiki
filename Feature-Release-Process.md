## Process for releasing web features. 

1. Make sure your component is documented in the [Installation Guides](https://github.com/baltimorecounty/baltimorecountymd.gov-assets/wiki#installation-guides).
1. Bring your development branch up to date with master, and them merge to master. 
    1. `git checkout <dev branch name>`
    1. `git merge master`
    1. Resolve conflicts.
    1. Commit.
    1. Verify on the [branches](https://github.com/baltimorecounty/baltimorecountymd.gov-assets/branches) page that your branch is 0 commits behind master.
    1. `git checkout master`
    1. `git merge <dev branch name>`
1. Create a release