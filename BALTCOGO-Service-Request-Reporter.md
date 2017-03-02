## Editing the categories
The categories for the Reporter are in [JSON](https://en.wikipedia.org/wiki/JSON) format, and are stored in SiteExecutive's Site Resources. 
* Site Resources > Assets > js > page-specific > CitySourced > categories.json

## Link-to-category dropdown pre-select
You can pre-select categories by appending a `categoryId` querystring value to the Reporter's URL. The category IDs can be looked up in the category JSON file (see entry on editing categories).

Example:
* `http://www.baltimorecountymd.gov/path/to/reporter.html?categoryId=1022244`

## Retrieving the form submission log file
In order to get a copy of the form submission log file, you'll need to contact NSU, and request the following file from the web server:
* `c:\logs\formSubmissions.log`