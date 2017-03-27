The *Nifty Tables* feature allows for certain behaviors to be added to tables on the BACO website. 

## Sortable tables

In order to make tables sortable by clicking on the column headers, you need only add two CSS classes, and ensure the table header cells are `<th>` elements.

CSS classes to add:

* `nifty-table` activates the *Nifty Tables* feature. This is required for all *Nifty Tables* behaviors.
* `nifty-table-sortable` activates the sorting behavior.

Example:

```HTML
<table class="nifty-table nifty-table-sortable">
    <tr>
        <th>Column Header 1</th>
        <th>Column Header 2</th>
        <th>Column Header 3</th>
    </tr>
    <tr>
        <td>Column content...</td>
        <td>Column content...</td>
        <td>Column content...</td>
    </tr>
    ... and so on
</table>
```
