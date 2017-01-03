## Instructions

1. Edit the form, making sure all form fields that are set to be *required* in SiteExecutive have meaningful names.
1. Add script to the form's advanced properties linking the field to the type of required validation you want.

  ```JavaScript
  $('#email').addClass('required-email');
  $('#volunteers').addClass('required-numeric');
  $('#cleanupDate').addClass('required-date');
  ```

1. Create a content inclusion with the following code in a HTML Snippet.

  ```HTML
  <script src="//cdnjs.cloudflare.com/ajax/libs/moment.js/2.17.1/moment.min.js"></script>
  <script src="//cdnjs.cloudflare.com/ajax/libs/validate.js/0.11.1/validate.min.js"></script>
  <script>
      baltimoreCounty.utility.cdnFallback.load(validate, '/ToBeDetermined/validate.min.js', false);
      baltimoreCounty.utility.cdnFallback.load(moment, '/ToBeDetermined/moment.min.js', false);
  </script>
  <script src="/ToBeDetermined/inline-form-validation.js"></script>
  <script>baltimoreCounty.utility.inlineFormValidation.init();</script>
  ```

1. Add the content inclusion from the last step into any form where you'd like inline validation.

### Validation classes:

* `required-email`
* `required-date`
* `required-phone`
* `required-zip`
* `required-zipPlusFour`

**Note:** Normal text fields do not require any setup beyond setting them to be *required* in SiteExecutive.