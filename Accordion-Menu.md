These instructions will help you to implement the new Accordion Menu in SiteExecutive. The Accordion Menu is meant to be used as a folder-level dynamic content component. 
## Instructions
1. Create a content inclusion with the [sample code](https://github.com/baltimorecounty/baltimorecountymd.gov-assets/blob/accordion-menu/js/README.md#accordion-menu) from the README file. This sample code is a template you'll want to customize with links to pages you want included in the menu.
 
    1. When you add the sample code, and save, SE will strip out the `<button>` tags. You'll need to do the `<button>` tags as HTML Snippets. 
    
    2. Once you've added the HTML Snippets and saved, SE will precede each snipped with a `&nbsp;` and follow each snippet with a `<span>&nbsp;</span>`. You'll need to delete these, or they will throw off the menu layout.

2. In SiteExecutive, navigate to the folder containing pages you'll want the Accordion Menu on. 
3. Open the "Dynamic Content" tab, and scroll down until you see the "Module: Local Navigation" section.
4. Change the module to use the content inclusion you created in step 1. 

**Note**: All relevant CSS and JS are included in the normal files used by the template, so you won't need to add in anything to "activate" the menu.