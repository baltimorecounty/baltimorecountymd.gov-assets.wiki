# Overview
The purpose of this document is to describe the process from start to finish to implement a bug, enhancement or feature into the Baltimore County Website.

Each week the technical resources will meet to address each area of this process.

# Adding Work
Bugs, enhancements and features need to be added as an [issue](https://github.com/baltimorecounty/baltimorecountymd.gov-assets/issues). An appropriate label must be created for the type of work. 

Each week the list of open [issues](https://github.com/baltimorecounty/baltimorecountymd.gov-assets/issues) will be reviewed and queued for work. When this happens the issue should be tagged with a project and a milestone. In most cases this will be a target version.

# Creating a Project for a Milestone
It's easy to create a project, just go [here](https://github.com/baltimorecounty/baltimorecountymd.gov-assets/projects) and select "New Project". Give the project an appropriate name.

Add the following columns:
1. **Todo** - Any bugs, enhancements, features to work on during this project
1. **In Development** - work is in progress/testing is done against dev.baltimorecountymd.gov
1. **Integrated** - work and testing has been completed in dev, code has been merged with the integration branch but code has not been uploaded to staging
1. **Ready for Testing** - Code has been uploaded to staging and is ready to be independently verified (aka not by the code monkey)
1. **In Testing** - Changes are actively being tested in Staging
1. **Rejected** - Changes were not up to snuff, more work is needed on that change. Item is to be moved back to todo (or in development if work starts immediately) and go back through the process.
1. **Ready for Release** - Changes pass tests and are ready to go in the wild

# Release
Once all of the work items are moved to the "Ready for Release Column" a release can be scheduled.

Things that need to happen at this point are:
* Verify and Build the Integration Branch
* Merge Integration Branch into Master
* Publish Release Notes
* Schedule Information Only Change Control