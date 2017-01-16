This guide describes the process for implementing the Content Filters for tables and unordered lists. This is a page-level component that is available for use on any internal page.

## Instructions

1. Remove any `<script>` tags from the page properties that include `$.uiTableFilter` code.
1. Depending on whether you want to filter a list or a table, start out with the [sample code](https://github.com/baltimorecounty/baltimorecountymd.gov-assets/blob/master/js/README.md#content-filter) for a table or a list as listed in the README file. This sample code will render the search box, "no results" message, and a template for the content to be filtered.
1. Below the content to be filtered, you'll need to add a content inclusion containing the HTML snippet containing the initialization code. This code will instruct the filter how to find various elements on the page. The following inclusions are available and contain the default settings:

    * Content_Inclusion > InternalPages > Content Filter > inclusion-init-list
    * Content_Inclusion > InternalPages > Content Filter > inclusion-init-table