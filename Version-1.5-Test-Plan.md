# Overview
This document contains all the test cases for the Version 1.5 release.

- [ ] [Test Case 1 - Nifty Forms – Request an Executive Citation](#test-case-1)
- [ ] [Test Case 2 - Nifty Forms – Request an Executive Citation with Keyboard Only](#test-case-2)
- [ ] [Test Case 3 - Homepage scrolls horizontally in IE11](#test-case-3)
- [ ] [Test Case 4 - Site autosearch text is too large on subpages](#test-case-4)
- [ ] [Test Case 5 - Content Filter Enhancement - Results are Filtered](#test-case-5)
- [ ] [Test Case 6 - Content Filter Enhancement - Filter clears properly](#test-case-6)
- [ ] [Test Case 7 - Content Filter Enhancement - User is notified that nothing matches their filter criteria](#test-case-7)

Completed By `<name goes here>` on `<date goes here>`

## Test Case 1
### Nifty Forms – Request an Executive Citation
A constituent should be able to successfully submit an Executive Citation.

### Precondition
The user requests 1 executive citation, with no files required

### Assumption
A supported browser is being used.

### Test Steps
1. Navigate to the [test page](http://staging.baltimorecountymd.gov/_Test/executivecitation.html)
1. Fill out the “Order a Document” section with arbitrary information. Document Type = “Executive Citation”. No “Supporting Document“ required.
1. Fill out the “Contact Information” with the Contact Name of “Test Test”. Fill out any other information with arbitray information.
1. Submit the form
### Expected Result
1. The form should submit with a success
1. Nothing should stand out about the form with regards to the radio buttons. They should not have been hard to use, or stick out in anyway

## Test Case 2
### Nifty Forms – Request an Executive Citation with Keyboard Only
A constituent should be able to successfully submit an Executive Citation without using their mouse.

### Precondition
The user requests 1 executive citation, with no files required

### Assumption
A supported browser is being used.

### Test Steps
1. Navigate to the [test page](http://staging.baltimorecountymd.gov/_Test/executivecitation.html)
1. Fill out the “Order a Document” section with arbitrary information. Document Type = “Executive Citation”. No “Supporting Document“ required.
1. Fill out the “Contact Information” with the Contact Name of “Test Test”. Fill out any other information with arbitray information.
1. Submit the form

### Expected Result
1. You should be able to move through the entire form with the keyboard
1. Radio buttons should reflect the keyboard input associated with those controls
1. The form should submit with a success
1. Nothing should stand out about the form with regards to the radio buttons. They should not have been hard to use, or stick out in anyway.

## Test Case 3
### Homepage scrolls horizontally in IE11
In no circumstances should a horizontal scroll bar be visible on the homepage

### Precondition
None

### Assumption
IE, Firefox and Chrome are browsers to test. In addition at least one mobile browser should also be tested.

### Test Steps
1. Navigate to the [test page](http://staging.baltimorecountymd.gov/_Test/index.html)
1. Increase and decrease the size of the browser window, pausing at different sizes

### Expected Result
1. You should not see a scroll bar under any circumstances
1. Homepage should look at it does at [www.baltimorecountymd.gov](http://www.baltimorecountymd.gov)

## Test Case 4
### Site autosearch text is too large on subpages
The search text should be 16px

### Precondition
None

### Assumption
IE, Firefox and Chrome are browsers to test. In addition at least one mobile browser should also be tested.

### Test Steps
1. Navigate to the [test page](http://staging.baltimorecountymd.gov/_Test/executivecitation.html)
1. Place your cursor in the search input at the top middle of the page
1. Type "clo"
1. You should see text 
1. Open another browser tab and navigate to [http://www.baltimorecountymd.gov/Agencies/](http://www.baltimorecountymd.gov/Agencies/)
1. Repeat steps 2 & 3
1. Compare the text size between the two pages

### Expected Result
1. Text should be smaller on the staging [page](http://staging.baltimorecountymd.gov/_Test/executivecitation.html) than on the production [page](http://www.baltimorecountymd.gov/Agencies/)

## Test Case 5
### Content Filter Enhancement - Results are Filtered
Despite usability enhancements the content filter should still filter content as it previously did.

### Precondition
User filters data to find what they are looking for quickly

### Assumption
IE, Firefox and Chrome are browsers to test. In addition at least one mobile browser should also be tested.

### Test Steps
1. Navigate to the [test page](http://staging.baltimorecountymd.gov/_Test/apply.html)
1. Place your cursor in the filter input just under the page title "Apply"
1. Type "JOB"

### Expected Result
1. You should see two listings with the words "Job" in the title

## Test Case 6
### Content Filter Enhancement - Filter clears properly
Despite usability enhancements the content filter should still filter content as it previously did.

### Precondition
User filters data to find what they are looking for quickly

### Assumption
IE, Firefox and Chrome are browsers to test. In addition at least one mobile browser should also be tested.

### Test Steps
1. Navigate to the [test page](http://staging.baltimorecountymd.gov/_Test/apply.html)
1. Place your cursor in the filter input just under the page title "Apply"
1. Type "marr"
1. Select the "X" in the top right side of the filter input

### Expected Result
1. The list should show all items in the table
1. The "X" should disappear and the filter input "marr" text should be cleared

## Test Case 7
### Content Filter Enhancement - User is notified that nothing matches their filter criteria 
Despite usability enhancements the content filter should still filter content as it previously did.

### Precondition
User filters data to find what they are looking for quickly

### Assumption
IE, Firefox and Chrome are browsers to test. In addition at least one mobile browser should also be tested.

### Test Steps
1. Navigate to the [test page](http://staging.baltimorecountymd.gov/_Test/apply.html)
1. Place your cursor in the filter input just under the page title "Apply"
1. Type "horse permit"

### Expected Result
1. A message should display "No Search Results...Please Try Another Search"
1. You should see an "X" on the right hand side of the filter input so that you can clear your search
