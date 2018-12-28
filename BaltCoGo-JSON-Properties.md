<table>
  <tr>
    <th>Property</th>
    <th>Type</th>
    <th>Required</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><code>name</code></td>
    <td>string</td>
    <td>Yes</td>
    <td>Category or issue label. Must map exactly to the label in CitySourced unless a parentName is also used.<br></td>
  </tr>
  <tr>
    <td><code>id</code></td>
    <td>string</td>
    <td>Yes</td>
    <td>Unique CitySourced ID. Must map exactly to the ID in CitySourced unless a parentName is also used.<br><br>Note: Dummy IDs (D######) are acceptable for issues that do not map to CitySourced.</td>
  </tr>
  <tr>
    <td><code>types</code></td>
    <td>object</td>
    <td>Yes</td>
    <td>Nests <code>name</code> and <code>id</code> for the specific issue types to be associated with each category.</td>
  </tr>
  <tr>
    <td><code>requiresLocation</code></td>
    <td>boolean</td>
    <td>No (default: true)</td>
    <td>Removes “Select Location” step from UI and submits issue with a default location of 400 Washington Ave. Intended for issues that have no physical location.</td>
  </tr>
  <tr>
    <td><code>note</code></td>
    <td>string, HTML enabled</td>
    <td>No</td>
    <td>Renders a conditional message to provide additional detail to the user.</td>
  </tr>
  <tr>
    <td><code>shouldDisableForm</code></td>
    <td>boolean</td>
    <td>No (default: false)</td>
    <td>Disables form from further completion and submission. Intended for issues that should not be submitted online. Always pair with a <code>note</code>.<br></td>
  </tr>
  <tr>
    <td><code>parentName</code></td>
    <td>string</td>
    <td>No</td>
    <td>When enabled, the <code>name</code> property will be shown in the UI, but the <code>parentName</code> will be used for mapping to CitySourced. Use this option when an issue should have different parent in the UI than its native parent in CitySourced.</td>
  </tr>
  <tr>
    <td><code>parentId</code></td>
    <td>integer</td>
    <td>No</td>
    <td>Use in conjunction with <code>parentName</code>. Use this option when an issue should have different parent in the UI than its native parent in CitySourced.</td>
  </tr>
</table>