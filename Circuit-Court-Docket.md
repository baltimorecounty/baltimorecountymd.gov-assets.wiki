This tool lists docket information for the circuit court.

## Installation Instructions

1. Reference the following JavaScript file from your page's `<head>` tag, found in Sitre Resources > Assets > js > page-specific > Docket. this file must be referenced *after* `templateinside.min.js`.
    * `docket.min.js`

1. Add the following HTML in a new HTML Snippet to your page:

```HTML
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

1. Publish!