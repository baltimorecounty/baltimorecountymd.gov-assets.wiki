https://www.baltimorecountymd.gov/iwant/report.html

## Verify Basic Functionality

### First Panel

1. On initial load, select **Next.** Verify that inline error messages appear and you cannot advance to the next panel.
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

## Verify Conditional Behavior
1. Return to the first panel.
1. Verify that selecting different top-level categories changes the sub-category.

### Animal Services
1. Select Pets and Animals Issue.
1. Select any sub-category.
1. Verify additional fields appear and disappear based on selections: Pet Type, Other Pet Type, Pet Sex, Primary Animal Color, Primary Animal Breed
1. Verify that *Next* can only be selected if all required fields are completed.

### Website Problem
1. Verify that selecting **Website Issue** immediately eliminates the second panel from the status bar.
1. Verify that **Next** can only be selected if all required fields are complete.
1. Verify that selecting Next advances to the next panel, **Provide Your Contact Information.** The usual second panel, Add a Location, is skipped.


