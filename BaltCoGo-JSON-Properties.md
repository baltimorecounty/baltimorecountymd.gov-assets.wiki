<table>
  <tr>
    <th>Property</th>
    <th>Type</th>
    <th>Required</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>name</td>
    <td>string</td>
    <td>Yes</td>
    <td>Category or issue label. Must map exactly to the label in CitySourced unless a parentName is also used.<br></td>
  </tr>
  <tr>
    <td>id</td>
    <td>string</td>
    <td>Yes</td>
    <td>Unique CitySourced ID. Must map exactly to the ID in CitySourced unless a parentName is also used.<br><br>Note: Dummy IDs (D######) are acceptable for issues that do not map to CitySourced.</td>
  </tr>
  <tr>
    <td>types</td>
    <td>object</td>
    <td>Yes</td>
    <td>Nests <span style="font-weight:bold">name </span>and <span style="font-weight:bold">id</span> for the specific issue types to be associated with each category.</td>
  </tr>
  <tr>
    <td>requiresLocation</td>
    <td>boolean</td>
    <td>No (default: true)</td>
    <td>Removes “Select Location” step from UI and submits issue with a default location of 400 Washington Ave. Intended for issues that have no physical location.</td>
  </tr>
  <tr>
    <td>note</td>
    <td>string, HTML enabled</td>
    <td>No</td>
    <td>Renders a conditional message to provide additional detail to the user.</td>
  </tr>
  <tr>
    <td>shouldDisableForm</td>
    <td>boolean</td>
    <td>No (default: false)</td>
    <td>Disables form from further completion and submission. Intended for issues that should not be submitted online. Always pair with a note.<br></td>
  </tr>
  <tr>
    <td>parentName</td>
    <td>string</td>
    <td>No</td>
    <td>When enabled, the “name” property will be shown in the UI, but the parentName will be used for mapping to CitySourced. Use this option when an issue should have different parent in the UI than its native parent in CitySourced.</td>
  </tr>
  <tr>
    <td>parentId</td>
    <td>integer</td>
    <td>No</td>
    <td>Use in conjunction with parentName. Use this option when an issue should have different parent in the UI than its native parent in CitySourced.</td>
  </tr>
</table>