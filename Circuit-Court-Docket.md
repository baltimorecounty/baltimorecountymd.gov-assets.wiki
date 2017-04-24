This tool lists docket information for the circuit court.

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