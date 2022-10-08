<html>
<head>
</head>

<body>
A list of tested plugins, working/not working. 
For some element plugins a valid default value must be set.

In Fabrik4? | Plugin | Usability | Working | Issue | Description
-- | -- | -- | -- | -- | --
  | community |   |   |   |  
Yes | content | Required | OK |   | seems to be ok 
  | **Cron:** |   |   |   |  
Yes | email | Popular |   |   |  
  | gcalsync |   |   |   |  
  | geocode |   |   |   |  
  | gmail |   |   |   |  
  | importcsv |   |   |   |  
  | notification |   |   |   |  
Yes | php | Popular |   |   |  
  | **Element:** |   |   |   |  
Yes | access | Optional | OK |   | 
No  | attending |   |   |   | JS console errors. Does not work in J!3. 
Yes | birthday | Optional | OK |   |  
No  | button |   |   |   | Does not work in J!3 
Yes | calc | Popular | OK |   | working: code, placeholders, ajax calc
Yes | captcha | Optional | OK |   | BS5 Updated. Didn't check working, but should be ok.
Yes | cascadingdropdown | Popular | OK |  | Working as dropdown, checkboxes, radios and autocomplete.
Yes | checkbox | Popular | OK |   | working: suboptions, eval populate, frontend add (with/without save additions) 
Yes | colourpicker | Optional | OK |   |  
No  | count |   |   |   |  
Yes | databasejoin | Popular | OK |   | working: data-where with placeholders and ajax-update, render dropdown, radio, checkbox (i.e. repeat table build correctly), frontend add/select
Yes | date | Popular | OK |   | 
Yes | digsig | Optional | OK |   |  
Yes | display | Optional | OK |   |  
Yes | dropdown | Popular | OK |   |
  | fbcomment |   |   |   |  
  | fblike |   |   |   |  
Yes | field | Required | OK |   |  
Yes | fileupload |  Popular | OK |   | Basic upload works, haven't tried all the various options but I don't see why they should not work 
Yes | folder | Optional | OK |   | 
Yes | googlemap | Optional | OK |   |  
  | googleometer |   |   |   |  
Yes | image | Optional | OK |   | 
Yes | internalid | Required | OK |   |  
Yes | ip | Optional | OK |   |  
Yes | jdate | Required | OK |   | 
Yes | jsperiodical | Optional |   |   |  
Yes | link | Optional | OK |   |  
Yes | lockrow | Optional | NOK | Yes | Working, but user is unable to unlock  
Yes | notes | Optional |   |   |  
Yes | password | Optional | OK |   |  
Yes | picklist | Optional | OK |   |  
Yes | radiobutton | Optional | OK |   |  
  | rating |   |   |   |  
Yes | sequence | Optional | OK |   |  
Yes | slider | Optional | OK |   |  
  | spotify |   |   |   |  
  | tags |   |   |   |  
Yes | textarea | Required | OK |   | ok, including WYSIWYG. Required because it's a default type for list creation via "Import"
Yes | thumbs | Optional | OK |   |  
Yes | time | Optional | OK |   |  
Yes | timer | Optional | OK |   | 
Yes | timestamp | Optional | OK |   |  
Yes | total | Optional | OK |   |  
Yes | user | Optional | OK |   | Needs BS5 styling  
Yes | usergroup | Optional | OK |   |  
Yes | viewlevel | Optional | OK |   |  
Yes | yesno | Popular | NOK |   | Needs work in formatting. Should change to basic BS5 yes/no toggler 
  | youtube |   |   |   |  
  | **Form:** |   |   |   |  
  | alphauserpoints |   |   |   |  
  | article |   |   |   |  
Yes | autofill | Popular | NOK | Yes | Working, but keeps asking for confirmation when set to yes. 
  | clone |   |   |   |  
Yes | comment | Optional | OK |   |  Tested for "Local commenting" only, other "Comment types" may be outdated
No  | confirmation |   |   |   | Re-edit does not work in J!3
Yes | consent | Optional |   |   |  
Yes | email | Optional | OK |   | (incl. PDF attachment, send to group) 
  | exif |   |   |   |  
  | ftp |   |   |   |  
  | j2store |   |   |   |  
  | joompush |   |   |   |  
Yes | juser | Optional | OK |   |  
  | kunena |   |   |   |  
Yes | limit | Optional |   |   |  
Yes | log | Optional |   |   |  
  | logs |   |   |   |  
  | mailchimp |   |   |   |  
  | mailgun |   |   |   |  
Yes | notification | Optional |   |   |  
Yes | paginate | Optional |   |   |  
  | paypal |   |   |   |  
Yes | php | Popular | OK |   | (onLoad, onBefore) working with default settings
Yes | receipt | Optional |   |   |  
Yes | redirect | Required  | OK |   | Seems to work OK. 
  | rest |   |   |   |  
  | salesforce |   |   |   |  
  | sms |   |   |   |  
  | stripe |   |   |   |  
  | subscriptions |   |   |   |  
  | twitter |   |   |   |  
Yes | upsert | Optional |   |   |  
  | zoom |   |   |   |  
  | **List:** |   |   |   |  
  | article |   |   |   |  
Yes | candeleterow | Popular | OK |   |  
Yes | caneditrow | Popular | OK |   |  
Yes | canviewrow | Popular | OK |   |  
Yes | copy | Optional | NOK | Yes | Working, but when setting Default on Copy for element to yes we get 'default error' 
 ? | download |   | NOK |   | If PDF=yes downloads a zip file with empty PDF's, same as in J!3 
Yes | email | Optional |   |   |  
Yes | js | Optional | OK |   |  
Yes | link | Optional | OK |   |  
Yes | listcsv | Optional |   |   |  
Yes | lockrow | Optional | NOK | Yes | See element lockrow
Yes | order | Optional | OK |   |  
Yes | php | Popular | OK |   | working with default settings 
Yes | php_events | Popular |   |   |  
  | pivot |   |   |   |  
  | radius_lookup |   |   |   |  
  | radius_search |   |   |   |  
Yes | update_col | Optional | OK |   | 
  | webservice |   |   |   |  
  | **Validationrule:** |   |   |   |  
  | akismet |   |   |   |  
Yes | areuniquevalues | Popular | OK |   |  
Yes | emailexists | Optional |   |   |  
Yes | isalphanumeric | Optional | NOK | Yes | Does not work (does not generate warning). Tested on a field element set as text and set as integer. 
Yes | isemail | Optional |   |   |  
Yes | isgreaterorlessthan | Popular |   |   |  
Yes | isiban | Optional |   |   |  
Yes | isnot | Popular |   |   |  
Yes | isnumeric | Optional | OK |   |  
Yes | isuniquevalue | Popular |   |   |  
Yes | notempty | Popular | OK |   | ok with default settings
  | openprovider |   |   |   |  
Yes | php | Optional | OK |   | ok with default settings
Yes | regex | Optional |   |   |  
Yes | specialchars | Optional |   |   |  
Yes | userexists | Optional |   |   |  
  | **Visualization:** |   |   |   |  
  | approvals |   |   |   |  
Yes | calendar | Optional |   |   |  
  | chart |   |   |   |  
  | coverflow |   |   |   |  
Yes | fullcalendar | Optional | OK |   |  maybe some styling missing
  | fusion_gantt_chart |   |   |   |  
  | fusionchart |   |   |   |  
Yes  | googlemap | Optional | OK |   |  
  | media |   |   |   |  
  | nvd3_chart |   |   |   |  
  | slideshow |   |   |   |  
  | timeline |   |   |   |  


</body>

</html>
