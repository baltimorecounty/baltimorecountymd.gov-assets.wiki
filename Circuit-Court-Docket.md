This tool lists docket information for the circuit court.

## Moving Parts

The docket page has a few moving parts, including the data file, API, and page.

1. **Data File**: bacoinfax.dat is pulled from another server (see the .gov's web service config for the IP). 
1. **Web Service**: [BCG web service](https://services.baltimorecountymd.gov/swagger/ui/index#!/Circuit32Court/Docket_Get) parses the data file, and outputs the docket info as JSON.
1. **Client**: The `docket.min.js` file digests the JSON and populates a handlebars template on the [Daily Docket page](https://www.baltimorecountymd.gov/Agencies/circuit/dailydocket/index.html).

## Behavior

* New data files are provided by the vendor twice a day. The web service checks for a new data file and refreshes its cache every 5 minute (TODO: Confirm this.)
* If no file is available, an alert is displayed indicating that information will be posted for the next court session as soon as it is available. (We phrase it this way because there's no way to know if the data isn't showing because of a system failure or because the court is closed due to holiday. Both scenarios result in a missing file on the server.)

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