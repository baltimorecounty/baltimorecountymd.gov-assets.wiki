# Overview
This document contains all the test cases for the Version 1.5 release.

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

