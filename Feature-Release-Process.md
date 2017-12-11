## Process for releasing web features
This is the standard process for the release of web features, once the [[definition of done]] has been satisfied.

_**All releases must be authorized by Heather List or Dan Fox.**_

1. Make sure your component is documented in the [Installation Guides](https://github.com/baltimorecounty/baltimorecountymd.gov-assets/wiki#installation-guides). Make sure you're documenting as if someone else will be following the directions. This should have already been done by now. Right?
1. Confirm the release timing with the team. 
1. Bring your development branch up to date with master, and them merge to master. 
    1. UPDATE YOUR LOCAL MASTER AND INTEGRATION!!!
    1. `git checkout <dev branch name>`
    1. `git merge integration`
    1. Resolve conflicts.
    1. Commit.
    1. Verify on the [branches](https://github.com/baltimorecounty/baltimorecountymd.gov-assets/branches) page that your branch is 0 commits behind integration.
    1. `git checkout integration`
    1. `git merge <dev branch name>`
1. Perform a final test of your feature in dev, overwriting the main `templateinside.min.js` and `inside-responsive.min.css` files so you can do a quick smoke test with the site.
1. Create a [release](https://github.com/baltimorecounty/baltimorecountymd.gov-assets/releases) for your feature(s), documenting what's being released or fixed.
1. Create a "Release v1.x" branch from master. This will serve as the target branch for hotfixes.
1. Coordinate the release materials with the team, and determine who will do the installation. 
1. After the release, send out the release note to the team. 

Congratulations! Your feature is out in the wild. Go you.
