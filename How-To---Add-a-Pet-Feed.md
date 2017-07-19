# How to Add a Pet Feed
In the [Animal Services](http://www.baltimorecountymd.gov/Agencies/animalservices/index.html) section of the county website, we have several different feeds for pets (lost, adoptable). This guide describes how to add one of these feed to a page in the site without going into super duper detail.

## Instructions

## Step 1 - Create the page
Add or identify the page you want to include the feed

## Step 2 - Add content
Add any required content to the page

## Step 3 - Add result container
Add a container to the page where you want to show the list. You will need to add this container to the source code inside the CMS where the page resides.

**Example**
```html
<div class="list-container">
<div class="adoptable-pet-list">&nbsp;</div><!-- this is where the data will go -->
</div>
```

## Step 4 - Add dependencies and JavaScript
You will need to add the following dependencies to the head section of your page
* [Pet Styles](/sebin/d/e/pets.css) - /sebin/d/e/pets.css
* [Handlebars](/sebin/t/i/handlebars.js) - /sebin/t/i/handlebars.js
* [BcList](/sebin/j/l/bc.list.test.js) - /sebin/j/l/bc.list.test.js

## Step 5 - Initialize and 

