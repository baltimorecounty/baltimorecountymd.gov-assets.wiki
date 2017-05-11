## SiteExecutive Feature Development Patterns and Processes

The following pattern will allow you to set up your feature in development without affecting the entire site. 

### SiteExecutive "walled garden" development pattern
1. Create a copy of an existing template, preceded with an underscore, and suffixed with the name of your feature. For example, make a copy of *red-inside* as *_red-inside-my-feature*.
1. Create a folder for your feature's assets in *Site Resources > Assets - Dev*.
1. Create a test page in *www.baltimorecounty.gov > _test* (or a sub-folder), and set it to use your new template.
1. If you're modifying the main JS or CSS (e.g., templateinside.min.js, inside-responsive.min.css, etc.), add those to the feature assets folder you created, and link them to the template. 

### Once you think you're done
1. Notify any other engineers working in the dev site that you're about to update the main JS and CSS for the dev site.
1. Update the main JS and CSS for the dev site, and move any other assets you need to into the *Site Resources* folder structure.
1. Smoke test your changes on the "normal" pages of the dev site. 
1. Get someone else to look at the changes to the "normal" pages of the dev site. 
1. Review the [[definition of done]] document and verify that you're done.
1. Create a draft release and add release notes for your feature (or add to an existing draft).