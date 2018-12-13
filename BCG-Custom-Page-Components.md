## Standard SE Content
Unless noted below, all web pages are standard Site Executive content pages.

## Dynamic Content
### Pages/Single-Page Apps
<table>
  <tr>
    <th>Page/Component</th>
    <th>Data Source</th>
    <th>Details</th>
  </tr>
  <tr>
    <td><a href="https://www.bcpl.info/blog">Blog</a></td>
    <td>SE Structured Content (JSON)</td>
    <td><ul><li>Structured content is consumed in JSON format via the <a href="https://services.bcpl.info">BCPL web service</a>.<li>Front-end UI is a React SPA.<li>The React app is uploaded to SE as the blog layout and landing page views.<li>Individual blog posts are vanilla SE structured content.</ul></td>
  </tr>
  <tr>
    <td><a href="https://www.bcpl.info/alerts.html">Emergency Alerts</td>
    <td>SE Structured Content (Scraped HTML)</td>
    <td><ul><li>SE structured content populates a <a href="https://www.bcpl.info/_structured-content/BCPL_Alerts">hidden page</a>, which is scraped by the <a href="https://services.bcpl.info">BCPL web service</a>.<li>JavaScript posts active messages and changes alert color based on issue type.</ul> </td>
  </tr>
  <tr>
    <td><a href="https://www.bcpl.info/events-and-programs/list.html">Events</a></td>
    <td>SignUp API</td>
    <td><ul><li>Event data is passed via the <a href="https://bcpl.evanced.info/api/swagger/ui/index#/SignupApi">Demco SignUp API</a> to the <a href="https://services.bcpl.info">BCPL web service</a>.<li>Front-end UI is an Angular SPA.</ul></td>
  </tr>
  <tr>
    <td><a href="https://www.bcpl.info/locations/index.html">Locations</a></td>
    <td>JSON Data File</td>
    <td><ul><li>JSON file is uploaded to SE. (See attributes.) <li>Front-end UI is an Angular SPA. <li>Map uses Google Maps API.</ul></td>
  </tr>
  <tr>
    <td><a href="https://www.bcpl.info/books-and-more/databases.html">Research Databases</a></td>
    <td>SE Structured Content (Scraped HTML)</td>
    <td><ul><li>SE structured content populates a <a href="https://www.bcpl.info/_structured-content/BCPL_Databases">hidden page</a>, which is scraped by the services server.<li>Front-end UI is an Angular SPA.</ul></td>
  </tr>
</table>

### Components/Widgets
<table>
  <tr>
    <th>Component</th>
    <th>Data Source</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>Book Cover Feed</td>
    <td>Polaris ContentXChange (JSON)<br /><a href="https://catalog.bcpl.lib.md.us/ContentXchange/APICarouselToolkit/1/57636/2?callback=callback"><em>Example</em></a></td>
    <td><ul><li>JSON data is consumed by our BCPL web service.<li>Front end display is a carousel or grid format utilizing slick.js.<li>Various display options and behavior of destination link anchor are configurable with <a href="https://github.com/baltimorecounty/BCPL-assets/wiki/Creating-a-Book-Carousel-or-Grid">custom attributes and JS settings</a>.</ul></td>
  </tr>
  <tr>
    <td>Events Feed</td>
    <td>Evanced API</td>
    <td><ul><li>Event data is passed via the Demco SignUp API to our services server.<li>Component front-end UI is Angular. Widget is embedded on SE page as content inclusion.<li>Some details of events display are configurable with <a href="https://github.com/baltimorecounty/BCPL-assets/wiki/Creating-a-Book-Carousel-or-Grid">custom attributes</a>.</ul></td>
  </tr>
  <tr>
    <td>Site Search</td>
    <td>Google Search Data</td>
    <td><ul><li>Search service is provided by Google CSE.<li>An embedded Google widget is styled to match the site.<li>Some limited control over search options is available in the CSE admin panel.<li>More specific control of the layout is configurable in the widget code and style from site CSS.</ul></td>
  </tr>
  <tr>
    <td><a href="https://www.bcpl.info/about-us/job-opportunities.html">Jobs</a></td>
    <td>SE Structured Content Viewlet</td>
    <td><ul><li>Basic job details are included as SE structured content to populate a "Current Opportunities" table on the website. Each entry links away to the full job description in the external jobs app, CyberRecruiter.</ul></td>
  </tr>
</table>

## External Applications
<table>
  <tr>
    <th>Application</th>
    <th>Data Source</th>
    <th>Details</th>
  </tr>
 <tr>
    <td><a href="https://www.governmentjobs.com/careers/baltimorecounty">Neogov</a></td>
    <td>External Tool</td>
    <td><ul><li>Neogov is hosted outside of the BCG site by www.governmentjobs.com.<li>Web Services can control basic brand elements including colors, logo and header image.<li>The UI cannot be customized, but< is generally usable, accessible and standards-compliant./ul></td>
  </tr>
  <tr>
  </tr>
</table>