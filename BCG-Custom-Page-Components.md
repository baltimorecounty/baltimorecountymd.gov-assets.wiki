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
    <td><a href="https://www.bcpl.info/blog">"BaltCoGo" Problem Reporter</a></td>
    <td>JSON Data File and CitySourced API</td>
    <td><ul><li>Front-end UI is an Angular SPA.<li>Data is passed via the <a href="https://services.baltimorecountymd.gov/swagger/ui/index#!/BaltCoGo/CreateReport_Post">BCG web service</a> to the CitySourced API.<li>Categories and issue types are controlled via a <a href="http://resources.baltimorecountymd.gov/Assets/js/page-specific/BaltCoGo/categories.json">JSON file</a> maintained by Web Services.</ul></td>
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
    <td><a href="https://www.baltimorecountymd.gov/agencies/animalservices/spay-neuter.html#request">Animal Services Spay/Neuter Calculator</a></td>
    <td>JavaScript File</td>
    <td><ul><li>The spay/neuter calculator is a small React-based decision tree.<li>The decision logic is maintained in a more <a href="http://resources.baltimorecountymd.gov/Assets/js/page-specific/animal-services/spay-neuter/spay-neuter.questionnaire.js">human-readable JS file</a> that can be updated by Web Services.<li>Updates generally occur a few times a year when the agency's grants and eligibility requirements change.</ul></td>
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
    <td><ul><li>Neogov is Baltimore County's HR application, hosted outside of the BCG site by www.governmentjobs.com.<li>Web Services can control basic brand elements including colors, logo and header image.<li>The UI cannot be customized, but< is generally usable, accessible and standards-compliant.</ul></td>
  </tr>
  <tr>
  </tr>
</table>