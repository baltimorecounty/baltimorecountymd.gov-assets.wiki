https://www.baltimorecountymd.gov/iwant/report.html

1. [[Verify Basic Functionality|BaltCoGo-Reporter-Test-Plan#verify-basic-functionality]]
1. [[Verify Conditional Functionality|BaltCoGo-Reporter-Test-Plan#verify-conditional-functionality]]
1. [[Verify Direct Linking via URL Query|BaltCoGo-Reporter-Test-Plan#direct-linking-via-url-query]]
1. [[Verify Conditional Notes|BaltCoGo-Reporter-Test-Plan#verify-conditional-notes]]
1. [[Verify Submission and Lookup Process|BaltCoGo-Reporter-Test-Plan#verify-submission-and-lookup-process]]


## Verify Basic Functionality

### First Panel

1. On initial load, select **Next.** Verify that inline error messages appear and you cannot advance to the next panel.
1. Verify that selecting different top-level categories changes the sub-category.
1. Select **Budget and Finance**, then **Property Taxes**, then enter a test description. Verify that error messages disappear as you complete the form.
1. Select **Next** and verify you advance to the next panel.
1. Select **Previous** and verify you return to the previous panel with your selections still intact. 
1. Select **Next** to advance to the second panel again.

### Second Panel

1. On initial load, verify that a Google map loads with no marker selected.
1. Begin typing a valid Baltimore County address for the service request. Verify that autocomplete populates after you begin typing the street name (for example, 400 Was...)
1. Verify an autocomplete address can be selected from the list by keyboard and by mouse.
1. Verify that a pin drops on the map when an address is selected.
1. Click the map within Baltimore County and verify that the map and the address update.
1. Click the map outside of Baltimore County and verify that no pin drops, and that the address clears with the error message, "You must select a location inside Baltimore County.
1. Select **Next** and verify that you cannot advance to the next panel.
1. Choose a valid Baltimore County address and verify that **Next** advances to the next panel.

### Third Panel

1. On initial load, Select "File Your Report" and verify that all text fields generate inline validation messages.
1. Enter valid text in each field and and verify that error messages disappear as soon as the issue is corrected.
1. Do not submit the issue.

## Verify Conditional Functionality

### Animal Services
1. Select Pets and Animals Issue.
1. Select any sub-category.
1. Verify additional fields appear and disappear based on selections: Pet Type, Other Pet Type, Pet Sex, Primary Animal Color, Primary Animal Breed.
1. Verify that *Next* can only be selected if all required fields are completed.

### Website Issue
1. Verify that selecting **Website Issue** immediately eliminates the second panel from the status bar.
1. Verify that **Next** can only be selected if all required fields are complete.
1. Verify that selecting Next advances to the next panel, **Provide Your Contact Information.** The usual second panel, **Add a Location**, is skipped.

### Accela Service Request Types
Request types that are integrated with Accela require additional contact information. Verify these request types include fields for First Name, Last Name, Street Address, City, ZIP, Email Address and Phone on the final panel:
* Building and Development
* Neighborhood
* Pets and Animals
* Unregistered Rental Property

## Direct Linking via URL Query
Verify the following links open the reporter with pre-selected categories:
* **Roads and Sidewalks > Pothole:** https://www.baltimorecountymd.gov/iwant/report.html?categoryId=1011072
* **Animal Complaints > No sub-category selected:** https://www.baltimorecountymd.gov/iwant/report.html?categoryId=1010169
* **Neighborhood Issue > No sub-category selected:** https://www.baltimorecountymd.gov/iwant/report.html?categoryId=1010152

## Verify Conditional Notes
1. Select various issues.
1. Verify that a yellow callout box appears as soon as an issue is selected. (Not all issues will have conditional notes.)
1. Verify the conditional text is relevant to the issue that's currently displayed.
1. Verify that text changes when different issues are selected.

## Verify Submission and Lookup Process
1. Complete a website issue report as described above.
1. Select **File Your Report.**
1. Verify a loading spinner appears briefly, followed by a green callout button indicating success.
1. Log in to the CitySourced console and verify the report was submitted, and that the fields are mapped correctly.
1. Verify you received an email with the issue number.
1. Visit www.baltimorecountymd.gov/followup and verify the number works.
1. When testing is complete, close the issue in CitySourced.

## JSON Properties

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