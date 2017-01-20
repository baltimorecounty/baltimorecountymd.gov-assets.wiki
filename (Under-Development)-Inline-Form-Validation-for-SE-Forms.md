## Instructions

1. Edit the form, making sure all form fields that are set to be *required* in SiteExecutive have meaningful names in the *Field Name* field setting. Additionally, make sure that all error message fields have a relevant task-based sentence instructing the user how the field should be filled.

1. Make a note of your form's ID, which is the form's name in SiteExecutive. This is listed in the "Desktop" tab, in the "Details" area. It is also the name of the form in the "Advanced Forms" module's form list.

1. Add script to the form's "Advanced Properties > Include Inline JavaScript" field linking the field to the type of required validation you want (see below for Validation Classes and Examples).

1. Navigate to the form's page in SiteExecutive, and add following code in a HTML Snippet to the bottom of the page, making sure to update the path to *forms.min.js* and the form ID.
```HTML
<script src="/path/to/forms.min.js"></script>
<script>baltimoreCounty.inlineFormValidation.init('form ID goes here');</script>
```
	
### Validation classes:

* `required-email`
* `required-date`
* `required-numeric`
* `required-phone`
* `required-zip`
* `required-zipPlusFour`
* `required-list`
* `required-checkbox-single`

**Note:** Normal text fields do not require any setup beyond setting them to be *required* in SiteExecutive.	

### Exceptions

Radio button lists and checkbox lists are set up by name instead of by ID. Use the *Field Name* value from SiteExecutive as the input name, and add the `required-list` validation class.

### Examples

Add the following script to the form's advanced properties to make a required field named "userEmail" validate as an email address.
```JavaScript
$('#userEmail').addClass('required-email');
```

Add the following script to the form's advanced properties to make a required field named "volunteerCount" validate as a number.
```JavaScript
$('#volunteerCount').addClass('required-numeric');
```

Add the following script to the form's advanced properties to make a required checkbox list (or radio button list) named "dogBreeds" validate as a checkbox list. The `required-list` class will figure out for itself whether you're using it on a radiobutton list or a checkbox list and act accordingly.
```JavaScript
$('input[name=dogBreeds]').addClass('required-list');
```
