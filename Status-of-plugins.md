<html>
<head>
</head>

<body>

**A list of tested plugins, working/not working.**  
**For some element plugins a valid default value must be set.**

## **Misc**
Planned for Fabrik4? | Plugin | Usability | Working | In Beta1? | Description
-- | -- | -- | -- | -- | --
  | community |   |   |   |  
Yes | content | Required | OK | YES  | seems to be ok 
## **Cron:**

Planned for Fabrik4? | Plugin | Usability | Working | In Beta1? | Description 
-- | -- | -- | -- | -- | --
Yes | email | Popular |  ok | Yes  |  
  | gcalsync |   |   |   |  
  | geocode |   |   |   |  
  | gmail |   |   |   |  
  | importcsv |   |   |   |  
  | notification |   |   |   |  
Yes | php | Popular |  ok | Yes  |  
## **Element:** 

Planned for Fabrik4? | Plugin | Usability | Working | In Beta1? | Description
-- | -- | -- | -- | -- | --
Yes | access | Optional | OK | Yes  | 
No  | attending |   |   |   | JS console errors. Does not work in Fabrik 3.10. 
Yes | birthday | Optional | OK | Yes  |  
No  | button |   |   |   | Does not work in Fabrik 3.10 
Yes | calc | Popular | OK | Yes  | working: code, placeholders, ajax calc
Yes | captcha | Optional | OK | Yes  | BS5 Updated. Didn't check working, but should be ok.
Yes | cascadingdropdown | Popular | OK | Yes | Working as dropdown, checkboxes, radios and autocomplete.
Yes | checkbox | Popular | OK | Yes  | working: suboptions, eval populate, frontend add (with/without save additions) 
Yes | colourpicker | Optional | OK |  Yes |  
No  | count |   |   |   |  
Yes | databasejoin | Popular | OK | Yes  | working: data-where with placeholders and ajax-update, render dropdown, radio, checkbox (i.e. repeat table build correctly), frontend add/select
Yes | date | Popular | OK | Yes  | 
Yes | digsig | Optional | OK | Yes  |  
Yes | display | Optional | OK | Yes  |  
Yes | dropdown | Popular | OK | Yes  |
  | fbcomment |   |   |   |  
  | fblike |   |   |   |  
Yes | field | Required | OK | Yes  |  
Yes | fileupload |  Popular | OK | Yes  | Basic upload works, haven't tried all the various options but I don't see why they should not work 
Yes | folder | Optional | OK | Yes  | 
Yes | googlemap | Optional | OK | Yes  |  
  | googleometer |   |   |   |  
Yes | image | Optional | OK |  Yes | 
Yes | internalid | Required | OK | Yes  |  
Yes | ip | Optional | OK | Yes  |  
Yes | jdate | Required | OK | Yes  | 
Yes | jsperiodical | Optional |   |   |  
Yes | link | Optional | OK | Yes  |  
Yes | lockrow | Optional | NOK | Yes | Working, but user is unable to unlock  
Yes | notes | Optional |   |   |  
Yes | password | Optional | OK | Yes  |  
Yes | picklist | Optional | OK | Yes  |  
Yes | radiobutton | Optional | OK | Yes  |  
  | rating |   |   |   |  
Yes | sequence | Optional | OK | Yes  |  
Yes | slider | Optional | OK | Yes  |  
  | spotify |   |   |   |  
  | tags |   |   |   |  
Yes | textarea | Required | OK | Yes  | ok, including WYSIWYG. Required because it's a default type for list creation via "Import"
Yes | thumbs | Optional | OK | Yes  |  
Yes | time | Optional | OK | Yes  |  
Yes | timer | Optional | OK | Yes  | 
Yes | timestamp | Optional | OK | Yes  |  
Yes | total | Optional | OK | Yes  |  
Yes | user | Optional | OK | Yes  |   
Yes | usergroup | Optional | OK | Yes  |  
Yes | viewlevel | Optional | OK | Yes  |  
Yes | yesno | Popular | OK | Yes  | I is now a basic BS5 yes/no toggler. 
  | youtube |   |   |   |  
## **Form:**
Planned for Fabrik4? | Plugin | Usability | Working | In Beta1? | Description
-- | -- | -- | -- | -- | --
  | alphauserpoints |   |   |   |  
  | article |   |   |   |  
Yes | autofill | Popular | OK | Yes  | Working, but keeps asking for confirmation when set to yes, same as in Fabrik 3.10. 
  | clone |   |   |   |  
Yes | comment | Optional | OK | Yes  |  Tested for "Local commenting" only, other "Comment types" may be outdated
No  | confirmation |   |   |   | Re-edit does not work in Fabrik 3.10
Yes | consent | Optional |   |   |  
Yes | email | Optional | OK | Yes  | (incl. PDF attachment, send to group) 
  | exif |   |   |   |  
  | ftp |   |   |   |  
  | j2store |   |   |   |  
  | joompush |   |   |   |  
Yes | juser | Optional | OK | Yes  |  
  | kunena |   |   |   |  
Yes | limit | Optional |   |   |  
Yes | log | Optional |   |   |  
  | logs |   |   |   |  
  | mailchimp |   |   |   |  
  | mailgun |   |   |   |  
Yes | notification | Optional |   |   |  
Yes | paginate | Optional |   |   |  
  | paypal |   |   |   |  
Yes | php | Popular | OK | Yes  | (onLoad, onBefore) working with default settings
Yes | receipt | Optional |   |   |  
Yes | redirect | Required  | OK | Yes  | Seems to work OK. 
  | rest |   |   |   |  
  | salesforce |   |   |   |  
  | sms |   |   |   |  
  | stripe |   |   |   |  
  | subscriptions |   |   |   |  
  | twitter |   |   |   |  
Yes | upsert | Optional |   |   |  
  | zoom |   |   |   |  
## **List:**

Planned for Fabrik4? | Plugin | Usability | Working | In Beta1? | Description
-- | -- | -- | -- | -- | --
  | article |   |   |   |  
Yes | candeleterow | Popular | OK | Yes  |  
Yes | caneditrow | Popular | OK | Yes  |  
Yes | canviewrow | Popular | OK | Yes  |  
Yes | copy | Optional | OK | Yes  |  
 ? | download |   | NOK |   | If PDF=yes downloads a zip file with empty PDF's, same as in Fabrik 3.10 
Yes | email | Optional | NOK|   |  Router issues
Yes | js | Optional | OK | Yes  |  
Yes | link | Optional | OK | Yes  |  
Yes | listcsv | Optional |   |   |  
Yes | lockrow | Optional | NOK | Yes | See element lockrow
Yes | order | Optional | OK | Yes  |  
Yes | php | Popular | OK | Yes  | working with default settings 
Yes | php_events | Popular |   |   |  
  | pivot |   |   |   |  
  | radius_lookup |   |   |   |  
  | radius_search |   |   |   |  
Yes | update_col | Optional | OK | Yes  | 
  | webservice |   |   |   |  
## **Validationrule:**
Planned for Fabrik4? | Plugin | Usability | Working | In Beta1? | Description
-- | -- | -- | -- | -- | --
  | akismet |   |   |   |  
Yes | areuniquevalues | Popular | OK | Yes  |  
Yes | emailexists | Optional | NOK | Yes | Tested with: Fail validation when email exists and User Element empty 
Yes | isalphanumeric | Optional | OK | Yes  |
Yes | isemail | Optional | OK | Yes  |  
Yes | isgreaterorlessthan | Popular | OK | Yes  |  
Yes | isiban | Optional | OK | Yes  |  
Yes | isnot | Popular | OK | Yes  |  
Yes | isnumeric | Optional | OK | Yes  |  
Yes | isuniquevalue | Popular | OK | Yes  | 
Yes | notempty | Popular | OK | Yes  | ok with default settings
  | openprovider |   |   |   |  
Yes | php | Optional | OK | Yes  | ok with default settings
Yes | regex | Optional |   |   |  
Yes | specialchars | Optional |   |   |  
Yes | userexists | Optional |   |   |  
## **Visualization:**
Planned for Fabrik4? | Plugin | Usability | Working | In Beta1? | Description
-- | -- | -- | -- | -- | --
  | approvals |   |   |   |  
  | calendar |   |   |   |  Deprecated in Fabrik 3.10
  | chart |   |   |   |  
  | coverflow |   |   |   |  
Yes | fullcalendar | Optional | OK | Yes  |  maybe some styling missing
  | fusion_gantt_chart |   |   |   |  
  | fusionchart |   |   |   |  
Yes  | googlemap | Optional | OK | Yes  |  
  | media |   |   |   |  
  | nvd3_chart |   |   |   |  
  | slideshow |   |   |   |  
  | timeline |   |   |   |  


</body>

</html>
