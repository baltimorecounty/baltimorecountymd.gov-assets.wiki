## Overview
What you need to work on this code repo.

## Software Requirements
* [NodeJs](https://nodejs.org/en/download/)
* [Git](https://git-scm.com/downloads)
* [Gulp](https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md)

## Other Requirements
* [GitHub Account](https://github.com/)

## Building Files for Distribution

### Setup
You will need to do these steps the first time you setup the project. You might have some of this software installed already, so skip any installation steps that aren't required.

1. Install [Git](https://git-scm.com/downloads)
1. [Clone this repository](https://help.github.com/articles/working-with-repositories/)
1. Install [Node](https://nodejs.org/download/)
1. Install [gulp](https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md)
1. Open terminal or command prompt to the root of your local repository
1. Run ``npm install`` to install all local dependencies.
1. Run ``npm install -g karma-cli`` to install the Karma command-line interface for running unit tests.
1. Run ``npm install phantomjs-prebuilt karma-phantomjs-launcher --save-dev`` to install the PhantomJS headless browser for unit testing.

### Build
1. Open terminal or command prompt to the root of your local repository
2. Run the ``gulp`` command

**This process above will do the following.**

1. Compile and minfiy all sass stylesheets to css and place them in the 'dist/css' folder
2. Create Homepage and Template js files into the 'dist/js' folder
3. Copy and minfiy Homepage and Template js files into the 'dist/js' folder
4. Copy and minfiy page-specific js files into the 'dist/js/page-specific' folder

*You may need to configure node for proxy, [here's](http://jjasonclark.com/how-to-setup-node-behind-web-proxy/) how.

### Run Unit Tests - Karma

1. Open terminal or command prompt to the root of your local repository
2. Run the ``karma start`` command

## Next Steps
Congratulations, you are now ready to [do some work](https://github.com/baltimorecounty/baltimorecountymd.gov-assets/wiki/Doing-Work)