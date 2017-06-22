The BALTCOGO Service Request Reporter allows constituents easy access to report a variety of issues.

## Installation Instructions

1. Upload the following files to SiteExecutive, and make note of their _sebin_ paths:

    * /dist/js/baltcogo-reporter.min.js
    * /dist/css/page-specific/citysourced-reporter.min.css
    * /dist/css/page-specific/citysourced-reporter-ie9.min.css
    * /mockups/animal-breeds.json
    * /mockups/animal-colors.json
    * /mockups/animal-types.json
    * /mockups/categories.json
    * /mockups/pet-types.json

1. Create new page with Red-Inside-TwoColumn template.

1. Add `<link>` tags pointing to the page's `<head>` pointing to the following CSS files, in this order:

    * `<link rel="stylesheet" href="{sebin path}/citysourced-reporter.min.css">`
    * `<!--[if IE lte 9]><link rel="stylesheet" href="{sebin path}/citysourced-reporter-ie9.min.css"><![endif]-->`
    * `<link rel="stylesheet" href="https://js.arcgis.com/4.3/esri/css/main.css">`

1. Add `<script>` tags to the page's `<head>` pointing to the following JS files, in this order:

    * `<script src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.6.1/angular.min.js"></script>`
    * `<script src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.6.1/angular-aria.min.js"></script>`
    * `<script src="https://js.arcgis.com/4.3/"></script>`
    * `<script src="{sebin path}/baltcogo-reporter.min.js"></script>`

1. Make sure you have the latest and greatest templateinside.min.js file on your template, since there are new utilities included that these modules are using.

1. Navigate to the /mockups/citysourced-reporter.html file in Github, and copy the contents of the `<body>` tag (but not the `<body>` tag itself). Paste this HTML into a SiteExecutive HTML snippet on your page.