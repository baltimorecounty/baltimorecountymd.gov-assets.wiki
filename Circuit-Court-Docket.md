This tool lists docket information for the circuit court.

## Moving Parts

The docket page has a few moving parts, including the data file, API, and page.

1. **Data File** - bacoinfax.dat is pulled from another server (see the .gov's web service config for the IP). 
1. **Web Service** - The .gov web service parses the data file, and outputs the docket info as JSON.
1. **Client** - The `docket.min.js` file digests the JSON and populates a handlebars template on the daily docket page.

## Installation Instructions

1. Reference the following JavaScript file from your page's `<head>` tag, found in Site Resources > Assets > js > page-specific > Docket:
    * `docket.min.js`

1. Add the following HTML in a new HTML Snippet to your page:
    ```HTML
    <h2 class="bc-docket-heading">Docket for <span id="docketDate"></span></h2>
    
    <table id="BACO_table" class="docket">
        <thead>
            <tr>
                <th class="BACOTableHeader">Name</th>
                <th class="BACOTableHeader">Case #</th>
                <th class="BACOTableHeader">Time</th>
                <th class="BACOTableHeader">Judge</th>
                <th class="BACOTableHeader">Room</th>
            </tr>
        </thead>
        <tbody>
        </tbody>
    </table>
    ```
3. Publish!