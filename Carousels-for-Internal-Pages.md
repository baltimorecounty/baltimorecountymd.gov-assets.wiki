Adding a carousel to an internal page is pretty straightforward, but does require a few steps. Once you've done this, you'll be a master of adding carousels to internal pages, and revered throughout the land.

## Deploy the Structured Content Item

1. Navigate to Site Resources > Structured Content > Carousels, and make a folder for your carousel. 
1. Select your folder and open the Folder Administration menu on the left side.
1. Click "Deploy Content Type Collection". In the window that appears:
    1. For **Type**, select "Internal_Page_Carousels".
    1. For **Title**, give your carousel an appropriate title.
    1. For **Template**, select "blank".
    1. For **URL Interpreter**, select "Date Oriented". 
    1. For **Number of Years**, enter "99".
    1. Click **Deploy**.

## Add New Carousel Slides

After following the above steps, you'll be on a **Content Administration** page. 

1. Click the **Create New Content** button.
1. Enter a **title**, which will be the "headline" of the carousel slide.
1. Enter a **description**, which will be the paragraph content of the carousel slide.
1. Select an **image** for your slide, and add descriptive text to the **alt** field.
1. Enter the **sort order** for the slide. This is a number indicating where in the sequence the slide should appear.
1. Click **Save and Preview**.

## Modify Existing Carousel Slides

1. From the **Content Administration** page, select the **Published Content** tab.
1. Click on a content item to edit. 

## Add the Carousel to a Page that Uses the Red-Inside-TwoColumn template

1. Open the page in edit mode. 
1. Click the **Insert Module** button (the icon is three blocks). 
1. Select the "Content Viewlet" module. 
1. For **Content Collection**, select the content type collection title you set up earlier. 
1. For **Viewlet**, select "Two-column-carousel". It should be the only option available after you select the content type collection. 
1. For **Max Results to Show**, enter "999" to ensure all of your slides are shown.
1. Switch to the HTML view of the page.
1. Add `<div class="carousel-wrapper">` and `<div class="carousel">` wrapping tags around your carousel. Example:
    ```HTML
    <div class="carousel-wrapper">
        <div class="carousel">
            (SiteExecutive markup for the viewlet module)
        </div>
    </div>
    ```
1. Save and Publish.

Congratulations! At this point, your carousel should be running smoothly on your page. 