# Structured Content (Site Executive)

## Displaying a WYSIWYG in a Content Viewlet
Use the code below to help include your WYSIWYG content.

```coldfusion
<cfmodule template="/#request.SEMap#/www/se/api/selectors/xeditor/convertor/render_via_cache.cfm"
  objectId="090AAF90A988E5383E55AA45ED40EA40"<!---  Select the Content type you want, near the bottom of the "Desktop" tab you will see an id--->
  dataId="benefits1919"<!---  include a descript of the widget, and some random numbers --->
  input="#local.content.getBenefit_Description().value#"<!---  You will need to write your entire contents of the the wysiwyg fiedl --->
  returnVar="local.getBenefit_Description"></cfmodule><!---  the variable name you want to call below --->

<!---  Actually Display the result of cfmodule above --->
#local.getBenefit_Description#
```