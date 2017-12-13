## Process for releasing a Hotfix
This is the nonstandard process for the release of web features, once the [[definition of done]] has been satisfied. This situation arises when an issue needs resolved in production asap.

_**All releases must be authorized by Heather List or Dan Fox.**_

1. Make sure your issue(s) is/are added to the [issue list](https://github.com/baltimorecounty/baltimorecountymd.gov-assets/issues). Make sure you're documenting as if someone else will be following the directions. This should have already been done by now. Right?
1. Confirm the release timing with the team. 
1. Bring your development branch up to date with master.
    1. UPDATE YOUR LOCAL MASTER AND INTEGRATION!!!
    1. `git checkout -b <dev branch name>`
    1. Make your fixes
    1. Commit.
    1. Push your changes to github
    1. Verify on the [branches](https://github.com/baltimorecounty/baltimorecountymd.gov-assets/branches) page that your branch is 0 commits behind master.
1. Perform a final test of your feature in dev.
1. Create a [release](https://github.com/baltimorecounty/baltimorecountymd.gov-assets/releases) for your Hotfix(es), documenting what's being released or fixed. Tip, copy an existing hotfix and update accordingly
1. Submit a Pull Request for your hotfix branch to master.
1. Once the previous pull request is performed, integrate master down to integration.
1. Coordinate the release materials with the team, and determine who will do the installation (in most cases it will probably be you). 
1. After the release, send out the release note to the team. 

Congratulations! Your hotfix is out in the wild. Go you.
