This guide will assist in setting up the SOLR search in SiteExecutive.

## Set up the search engine

## Set up the search box

1. Create a HTML file with the following content: 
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

1. Using the HTML file you created, replace the following file: Site Resources > Content_Inclusion > SEtemplates > Shared > search.html