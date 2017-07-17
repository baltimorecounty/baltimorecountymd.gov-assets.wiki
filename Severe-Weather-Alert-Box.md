The severe weather alert box works automatically when it finds a `.callout` box wrapping a `<div>` with an id of `severeweatherclosing`. It reads the first paragraph, and if it doesn't find the word "open", the callout is displayed.

Example:

```HTML
<div class="callout_box" style="display:none;">
    <div id="severeweatherclosing">
        <p>Open</p>
        <p><a title="Get the latest closing information." href="http://www.baltimorecountymd.gov/Agencies/animalservices/">Animal Services</a></p>
        <p>All Baltimore County Animal Services facilities are open and operating normally.&nbsp;</p>
    </div>
</div>
```