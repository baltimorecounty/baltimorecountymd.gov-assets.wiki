## Instructions

1. Edit the form, making sure all form fields that are set to be *required* in SiteExecutive have meaningful names.

1. Make a note of your form's ID, which is the form's name in SiteExecutive. This is listed in the "Desktop" tab, in the "Details" area. It is also the name of the form in the "Advanced Forms" module's form list.

1. Add script to the form's advanced properties linking the field to the type of required validation you want.

  ### Examples
  ```JavaScript
  $('#email').addClass('required-email');
  $('#volunteers').addClass('required-numeric');
  $('#cleanupDate').addClass('required-date');

  // Radio button lists and checkbox lists are setup by name instead of ID.
  $('input[name=myCheckboxList]').addClass('required-list');
  $('input[name=myRadioList]').addClass('required-list');
  ```

1. Navigate to the form's page in SiteExecutive, and add following code in a HTML Snippet to the bottom of the page, making sure to update the path to *forms.min.js* and the form ID:

  ```HTML
  <script src="/path/to/forms.min.js"></script>
  <script>baltimoreCounty.utility.inlineFormValidation.init('form ID goes here');</script>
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