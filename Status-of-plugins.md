<html>
<head>
</head>

<body>

**A list of tested plugins, working/not working.**  
**For some element plugins a valid default value must be set.**

## **Misc**
Planned for Fabrik4? | Plugin | Usability | Working | In latest version | Description
-- | -- | -- | -- | -- | --
  | community |   |   |   |  
Yes | content | Required | OK | YES  | seems to be ok 
## **Cron:**

Planned for Fabrik4? | Plugin | Usability | Working | In latest version | Description 
-- | -- | -- | -- | -- | --
Yes | email | Popular |  ok | Yes  |  
  | gcalsync |   |   |   |  
  | geocode |   |  ok | Yes  |  
  | gmail |   |   |   |  
  | importcsv |   |  ? | Yes  |  
  | notification |   |   ?| Yes  |  
Yes | php | Popular |  ok | Yes  |  
## **Element:** 

Planned for Fabrik4? | Plugin | Usability | Working | In latest version | Description
-- | -- | -- | -- | -- | --
Yes | access | Optional | OK | Yes  | 
No  | attending |   |   |   | JS console errors. Does not work in Fabrik 3.10. 
Yes | birthday | Optional | OK | Yes  |  
Yes | button | Optional  | OK  |  Yes | 
Yes | calc | Popular | OK | Yes  | 
Yes | captcha | Optional | OK | Yes  | BS5 Updated. Didn't check working, but should be ok.
Yes | cascadingdropdown | Popular | OK | Yes | 
Yes | checkbox | Popular | OK | Yes  |  
Yes | colourpicker | Optional | OK |  Yes |  
No  | count |   |?   |  yes |  
Yes | databasejoin | Popular | OK | Yes  | 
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
Yes | notes | Optional | ?  |  yes |  
Yes | password | Optional | OK | Yes  |  
Yes | picklist | Optional | OK | Yes  |  
Yes | radiobutton | Optional | OK | Yes  |  
Yes | rating | Optional  | OK  | Yes  |  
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
Yes | yesno | Popular | OK | Yes  | It is now a basic BS5 yes/no toggler. 
  | youtube |   |   |   |  
## **Form:**
Planned for Fabrik4? | Plugin | Usability | Working | In latest version? | Description
-- | -- | -- | -- | -- | --
  | alphauserpoints |   |   |   |  
  | article |   | OK | YES |  
Yes | autofill | Popular | OK | Yes  | Working, but keeps asking for confirmation when set to yes, same as in Fabrik 3.10. 
  | clone |   |   |   |  
Yes | comment | Optional | OK | Yes  |  Tested for "Local commenting" only, other "Comment types" may be outdated
No  | confirmation |   |   |   | Re-edit does not work in Fabrik 3.10
Yes | consent | Optional |  ? |  yes |  
Yes | email | Optional | OK | Yes  |  
  | exif |   |   |   |  
  | ftp |   |   |   |  
  | j2store |   |   |   |  
  | joompush |   |   |   |  
Yes | juser | Optional | OK | Yes  |  
  | kunena |   |   |   |  
Yes | limit | Optional |   | yes  |  
Yes | log | Optional |   |  yes |  
  | logs |   |   |   |  
  | mailchimp |   |   |   |  
  | mailgun |   |   |   |  
Yes | notification | Optional |  ? |  yes |  
Yes | paginate | Optional |  ? |  yes |  
  | paypal |   |   |   |  
Yes | php | Popular | OK | Yes  | 
Yes | receipt | Optional | OK  |   |  
Yes | redirect | Required  | OK | Yes  |  
  | rest |   |   |   |  
  | salesforce |   |   |   |  
  | sms |   |   |   |  
  | stripe |   |   |   |  
  | subscriptions |   |   |   |  
  | twitter |   |   |   |  
Yes | upsert | Optional | OK | YES |  
  | zoom |   |   |   |  
## **List:**

Planned for Fabrik4? | Plugin | Usability | Working | In latest version? | Description
-- | -- | -- | -- | -- | --
  | article |   |   |   |  
Yes | candeleterow | Popular | OK | Yes  |  
Yes | caneditrow | Popular | OK | Yes  |  
Yes | canviewrow | Popular | OK | Yes  |  
Yes | copy | Optional | OK | Yes  |  
 ? | download |   | NOK |  yes | If PDF=yes downloads a zip file with empty PDF's, same as in Fabrik 3.10 
Yes | email | Optional | OK| Yes  |  Router issue fixed
Yes | js | Optional | OK | Yes  |  
Yes | link | Optional | OK | Yes  |  
Yes | listcsv | Optional |  ok | yes  |  
Yes | lockrow | Optional | NOK | Yes | See element lockrow
Yes | order | Optional | OK | Yes  |  
Yes | php | Popular | OK | Yes  |  
Yes | php_events | Popular |  Yes |   |  
  | pivot |   |   |   |  
  | radius_lookup |   |   |   |  
  | radius_search |   |   |   |  
Yes | update_col | Optional | OK | Yes  | 
  | webservice |   |   |   |  
## **Validationrule:**
Planned for Fabrik4? | Plugin | Usability | Working | In latest version? | Description
-- | -- | -- | -- | -- | --
  | akismet |   |   |   |  
Yes | areuniquevalues | Popular | OK | Yes  |  
Yes | emailexists | Optional | OK | Yes |  
Yes | isalphanumeric | Optional | OK | Yes  |
Yes | isemail | Optional | OK | Yes  |  
Yes | isgreaterorlessthan | Popular | OK | Yes  |  
Yes | isiban | Optional | OK | Yes  |  
Yes | isnot | Popular | OK | Yes  |  
Yes | isnumeric | Optional | OK | Yes  |  
Yes | isuniquevalue | Popular | OK | Yes  | 
Yes | notempty | Popular | OK | Yes  | 
  | openprovider |   |   |   |  
Yes | php | Optional | OK | Yes  | 
Yes | regex | Optional |   | Yes  |  
Yes | specialchars | Optional | OK | YES |  
Yes | userexists | Optional |   |   |  
## **Visualization:**
Planned for Fabrik4? | Plugin | Usability | Working | In latest version? | Description
-- | -- | -- | -- | -- | --
  | approvals |   |   |   |  
no  | calendar |   |   |   |  Deprecated in Fabrik 3.10
  | chart |   |   |   |  
  | coverflow |   |   |   |  
Yes | fullcalendar | Optional | OK | Yes  |  maybe some styling missing
  | fusion_gantt_chart |   |   |   |  
  | fusionchart |   |   |   |  
Yes  | googlemap | Optional | OK | Yes  |  
  | media |   |   |   |  
  | nvd3_chart |   |   |   |  
  | slideshow |   |   | yes  |  
  | timeline |   |   |   |  


</body>

</html>
