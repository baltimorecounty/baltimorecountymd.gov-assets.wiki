The BALTCOGO Service Request Follow-up Viewer allows constituents easy access to check on reports for a variety of issues.

## Installation Instructions
1. Add `<script>` tags to the page's `<head>` pointing to the following JS files from Site Resources > Assets > js > page-specific > CitySourced, in this order:
    * `citysourced-viewer-googleMaps.min.js`
    * `citysourced-viewer.min.js`

1. Add `<link>` tags pointing to the page's `<head>` pointing to the following CSS files from Site Resources > Assets > stylesheets > Page Specific > CitySourced, in this order:
    * `citysourced-viewer.min.css`

1. Make sure you have the latest and greatest `templateinside.min.js` file on your template, since there are new utilities included that these modules are using.

1. Navigate to the `/mockups/citysourced-viewer.html` file in Github, and copy the contents of the `<body>` tag (but not the `<body>` tag itself). Paste this HTML into a SiteExecutive HTML snippet on your page.