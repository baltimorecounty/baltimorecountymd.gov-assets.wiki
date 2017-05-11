DRAFT

Purpose of this document is to clarify the exact steps it takes to create a feature or resolve an issue.

1. Get the latest integration branch `git checkout origin integration`
1. Create feature or issue branch ` git checkout -b branch-name integration`
1. Make Changes
1. Commit Changes and Push to Remote Repo `git commit` and `git push`
1. [Push any changes to dev](https://github.com/baltimorecounty/baltimorecountymd.gov-assets/wiki/SiteExecutive-Feature-Development-Patterns-and-Processes)
1. When you are happy with the changes, Submit a Pull Request from the feature/issue branch to the integration branch
1. Pull request will need to be reviewed, and if approved, merged to master by reviewer???
1. Switch to integration branch and get the latest `git checkout origin integration`