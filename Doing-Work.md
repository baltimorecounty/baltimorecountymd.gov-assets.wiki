## Overview
The purpose of this document is to describe how you go about fixing a bug or implementing an enhancement or feature.

## Process
1. Identify the work item (see [Adding Work](https://github.com/baltimorecounty/baltimorecountymd.gov-assets/wiki/Managing-Work#adding-work))
1. Navigate to your Local _integration_ branch `git checkout integration`
1. Update your Local _integration_ branch `git pull`
1. Create a branch for your work `git checkout -b <branch-name> integration`
1. Make your changes `git commit`
1. Run gulp task in the command line to create the distribution files `gulp` in order to rebuild the distribution files
1. Commit the results of running your gulp task with a commit message of "rebuild"
1. Upload the required distribution files and test your changes on dev.baltimorecountymd.gov
1. Once the changes look good on dev, navigate back to your local _integration_ branch `git checkout integration`
1. Update _integration_ branch `git pull`
1. Switch back to your branch `git checkout <branch-name>`
1. Merge _integration_ with <branch-name> `git merge integration`
1. Push your local changes to github `git push`
1. Submit a [pull request](https://github.com/baltimorecounty/baltimorecountymd.gov-assets/branches) for your <branch-name> through the Github web app.

## Next Steps
Once a pull request is submitted, your code will be reviewed by another member of the team. It will either be approved and merged by the reviewer or a comment will be made to make some adjustments. If successful, the work item needs to be moved into the Integration column for the active project. If extra work is required, repeat the process, until successful.

## See Also
* [[Getting Started as a Developer]]
* [[Managing Work]]
* [[Feature Release Process]]
 