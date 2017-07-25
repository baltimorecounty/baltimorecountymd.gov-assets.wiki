# Overview
In the [Animal Services](http://www.baltimorecountymd.gov/Agencies/animalservices/index.html) section of the county website, we have several different feeds for pets (lost, adoptable). This guide describes how to add one of these feed to a page in the site without going into super duper detail.

## Instructions

### Step 1 - Create the page
Add or identify the page you want to include the feed. If the page is similar to an existing pet list, go ahead and copy that page, should be pretty easy to update. If you do this, some of the steps below should be already done as well.

### Step 2 - Add/Edit content
Pretty straightforward here, adjust any content as needed

### Step 3 - Add tabs
For now we are using tabs to allow the user to switch between different types of animals. You will need to place an html snippet in your page directly above where you want to display your results. 

The snippet is:
```html
<div class="blog-tabs adoptable-pet-tabs">
  <ul>
    <li><a class="adoptable-all active" data-type="all" title="See a complete list of pets available for adoption." href="#all">All</a></li>
    <li><a class="adoptable-cat" data-type="cat" title="See all cats available for adoption." href="#cats">Cats</a></li>
    <li><a class="adoptable-dog" data-type="dog" title="See all dogs available for adoption." href="#dogs">Dogs</a></li>
    <li><a class="adoptable-other" data-type="other" title="See all other animals available for adoption." href="#others">Other</a></li>
  </ul>
</div>​
```

*Note*: you will probably want to change the name of the tabs class to something that better matches the purpose of the list and make sure you use that accordingly when creating your javascript file for the list (Step 6)

### Step 3 - Add result container
Add a container to the page where you want to show the list. You will need to add this container to the source code inside the CMS where the page resides.

**Example**
```html
<div class="list-container">
  <div class="adoptable-pet-list">&nbsp;</div><!-- this is where the data will go -->
</div>
```

### Step 5 - Add dependencies and JavaScript
You will need to add the following dependencies to the head section of your page
* [Pet Styles](/sebin/d/e/pets.css) - /sebin/d/e/pets.css
* [Handlebars](/sebin/t/i/handlebars.js) - /sebin/t/i/handlebars.js
* [BcList](/sebin/j/l/bc.list.test.js) - /sebin/j/l/bc.list.test.js

### Step 6 - Create your feed specific JavaScript file
This process can be improved but for now copy a file like [this](https://github.com/baltimorecounty/baltimorecountymd.gov-assets/blob/integration/js/page-specific/animal-services/lost-pets.js) and modify it to your needs. You will need to talk to the developer to get the url of the data. Be sure to use the same ```containerClass``` and selectors throughout the javascript or some features may not work. You will want to upload it to the cms once this has been completed.

**Note**: It is important to make sure that your script is pointing to the right environments. This not only includes the web service but also template. The template is sometimes hard to determine where it is pointing due to the nature of how the cms structures it's resources.

### Step 7 - Add your JavaScript file to your page
Add the file you just added to the head of your page

### Step 8 - Test and Celebrate
Ensure your list is showing. If it is and you are happy jump for joy. If not go yell at a developer, he or she should be able to help you out.

