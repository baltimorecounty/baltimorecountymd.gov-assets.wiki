This guide will assist in setting up the SOLR search engine built into SiteExecutive, including the auto-completing search box.

## Set up the search application
1. Navigate to the _folder_ where you want to create your search results page. 
1. Open the _Folder Administration_ menu on the right side of the _Desktop_ tab.
1. Click _Deploy Application_, and make the following application settings:
    1. In the _Name_ field, enter "Site Search".
    1. In the _Application_ dropdown, select "Search Application".
    1. Click _Save_.
1. Set the page properties as you wish, but make sure _Use Default Style_ is set to "no".
1. Reference the following CSS file from the new search results page's `<head>` tag:
    * Site Resources > Assets > stylesheets > Page Specific > SOLR-Search-Results > search-results.min.css

## Set up the search box

1. Create an HTML file with the following content: 
    ```HTML
    <div class="search-text">
        <form id="search-form" class="search-form" action="/_test/solr/DotGovSearch">
            <div class="table-cell">
                <label class="search-label" for="search">Search</label>
                <input class="search-input" id="search"  name="search" placeholder="Search for agencies, services and more..." type="text"/>
            </div>
            <div class="table-cell">
                <input class="search-button" autocomplete="off" value="Search" name="sa" type="submit"/>
            </div>
        </form>
    </div> 
    ```

1. Using the HTML file you created, replace the following file: 
    * Site Resources > Content_Inclusion > SEtemplates > Shared > search.html