## Overview
The following test cases should be conducted prior to each and every release

- [ ] Test Case 1 - Homepage
- [ ] Test Case 2 - Severe Weather and Closing Information
- [ ] Test Case 3 - Circuit Court Daily Docket
- [ ] Test Case 4 - Adopt a Pet
- [ ] Test Case 5 - Do Business in Baltimore County
- [ ] Test Case 6 - Fastrack Contact Webmaster Form
- [ ] Test Case 7 - Spay and Neuter Services Package - Eligible
- [ ] Test Case 8 - Spay and Neuter Services Package - Not Eligible
- [ ] Test Case 9 - Report Destruction of Property - Qualify (Coplogic Decision Tree)
- [ ] Test Case 10 - Report Destruction of Property - Do Not Qualify (Coplogic Decision Tree)


## Test Case 1
### Homepage
The county homepage renders properly

### Assumption
A supported browser is being used.

### Test Steps
1. Navigate to the [test homepage](http://staging.baltimorecountymd.gov/)

### Expected Result
1. Carousel renders and animates.
1. Recent news snippets display.
1. Global nav can be toggled to show/hide at mobile size.

## Test Case 2
### Severe Weather and Closing Information
The county severe weather page renders properly
### Assumption
A supported browser is being used.

### Test Steps
1. Navigate to the [test page](http://staging.baltimorecountymd.gov/_Test/severe-weather.html)

### Expected Result
1. Current status of BCG displayed at top of page (usually a green check mark)
1. Individual agency statuses listed with icons in table below.
1. Reducing the window to mobile size causes the table to shrink. Agency status icons disappear and the rows become color-coded instead.


## Test Case 3
### Circuit Court Daily Docket
The county daily docket page renders properly

### Assumption
A supported browser is being used.

### Test Steps
1. Navigate to the [test page](http://staging.baltimorecountymd.gov/_Test/docket.html)

### Expected Result
1. Table shows next day’s court cases.
1. Rows are sortable.
1. Content is filterable.
1. Scrolling down the page renders a back-to-top arrow in lower right corner. Selecting the arrow scrolls to top of page and arrow disappears.

## Test Case 4
### Adopt a Pet
The county adopt a pet page renders properly

### Assumption
A supported browser is being used.

### Test Steps
1. Navigate to the [test page](http://staging.baltimorecountymd.gov/_Test/pet-adoption.html)

### Expected Result
1. List of adoptable pets loads.
1. Tabs are navigable.

## Test Case 5
### Do Business in Baltimore County
The county Do Business in Baltimore County renders properly

### Assumption
A supported browser is being used.

### Test Steps
1. Navigate to the [test page](http://staging.baltimorecountymd.gov/_Test/executivecitation.html)
1. View the local nav near the left hand side of the screen

### Expected Result
1. Local navigation expands/collapses.

## Test Case 6
### Fastrack Contact Webmaster Form
The county Fastrack from renders and works properly

### Assumption
A supported browser is being used.

### Test Steps
1. Navigate to the [test page](http://staging.baltimorecountymd.gov/_Test/fasttrack)
1. Fill out the form with test data
1. Submit the form

### Expected Result
1. Fastrack form can be submitted and initiates workflow.
1. A confirmation email is generated to webmaster@baltimorecountymd.gov.

## Test Case 7
### Spay and Neuter Services Package - Eligible 
The county Spay and Neuter Services Package renders properly

### Assumption
A supported browser is being used.

### Test Steps
1. Navigate to the [test page](http://staging.baltimorecountymd.gov/_Test/spayneuter.html)
1. Go to the bottom of the page to the section "Do You Qualify for a Discount Appointment?"
1. "Are you a Baltimore County Resident?" < Select Yes
1. "Do you receive public assistance?" < Select No
1. "What is your ZIP code?" < 21204
1. Select "Check Eligibility" button

### Expected Result
1. See a success message in a green box, saying "You're eligible for a ..."

## Test Case 8
### Spay and Neuter Services Package - Not Eligible 
The county Spay and Neuter Services Package renders properly

### Assumption
A supported browser is being used.

### Test Steps
1. Navigate to the [test page](http://staging.baltimorecountymd.gov/_Test/spayneuter.html)
1. Go to the bottom of the page to the section "Do You Qualify for a Discount Appointment?"
1. "Are you a Baltimore County Resident?" < Select No

### Expected Result
1. See a message in a red box, saying "We're sorry. Only County residents are eligible for discount spay or neuter procedures."

## Test Case 9
### Report Destruction of Property - Qualify (Coplogic decision tree)
The county Report Destruction of Property renders and functions properly

### Assumption
A supported browser is being used.

### Test Steps
1. Navigate to the [test page](http://staging.baltimorecountymd.gov/_Test/destructionofproperty.html)
1. Go to the "Report Qualifications" section
1. "Are there any known suspects?" < Select No
1. "Is there any evidence?" < Select No
1. "Does this crime appear to have been motivated by hate or bias?" > Select No
1. "Is there graffiti involved?" > Select No
1. "Is the property a motor vehicle?" > Select No
1. Select File Report

### Expected Result
1. See a success message in a green box, saying "Your report is qualified to file online."
2. See a modal with a disclaimer

## Test Case 10
### Report Destruction of Property - Do Not Qualify (Coplogic decision tree)
The county Report Destruction of Property renders and functions properly

### Assumption
A supported browser is being used.

### Test Steps
1. Navigate to the [test page](http://staging.baltimorecountymd.gov/_Test/destructionofproperty.html)
1. Go to the "Report Qualifications" section
1. "Are there any known suspects?" < Select No
1. "Is there any evidence?" < Select Yes

### Expected Result
1. See a message in a red box, saying "Sorry, your report does not qualify to file online. You need to file by calling the non-emergency number at 410-887-2222 or visiting your local precinct."

