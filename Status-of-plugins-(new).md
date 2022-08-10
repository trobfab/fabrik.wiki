<html>
<head>
</head>

<body>
A list of tested plugins, working/not working. 
For all element plugins a valid default value must be set.

In Fabrik4? | Plugin | Priority | Working | Issue | Description
-- | -- | -- | -- | -- | --
  | community |   |   |   |  
Yes | content |   | OK  |   | seems to be ok 
  | **Cron:** |   |   |   |  
Yes | email |   |   |   |  
  | gcalsync |   |   |   |  
  | geocode |   |   |   |  
  | gmail |   |   |   |  
  | importcsv |   |   |   |  
  | notification |   |   |   |  
Yes | php |   |   |   |  
  | **Element:** |   |   |   |  
Yes | access |   | OK  |   | Updated and working 
No  | attending |   |   |   | JS console errors. Does not work in J!3. 
Yes | birthday |   | OK  |   | But day/month/year not inline (yet) 
Yes | button |   |   |   |  
Yes | calc | Must-have  | OK  |   |  working: code, placeholders, ajax calc
Yes | captcha |   |   |   |  
Yes | cascadingdropdown | Must-have  |   |   |  
Yes | checkbox | Must-have  | NOK  |   | working: suboptions, eval populate, frontend add (with/without save additions) Needs BS5 update
Yes | colourpicker |   | OK  |   | Updated and working 
Yes | count |   |   |   |  
Yes | databasejoin | Must-have  | OK  |   |  working: data-where with placeholders and ajax-update, render dropdown, radio, checkbox (i.e. repeat table build correctly), frontend add/select
Yes | date | Must-have  | NOK  | #203  |  
  | digsig |   |   |   |  
Yes | display |   | OK  |   |  
Yes | dropdown | Must-have  | NOK  |   | Needs BS5 update
  | fbcomment |   |   |   |  
  | fblike |   |   |   |  
Yes | field | Required  | OK  |   |  
Yes | fileupload |   |   |   |  
Yes | folder | Optional  | OK  |   | Updated and working 
Yes | googlemap |   |   |   |  
  | googleometer |   |   |   |  
Yes | image |   | OK  |   | Updated and working 
Yes | internalid | Required  | OK  |   |  
Yes | ip | Optional  | OK  |   | Updated and working 
Yes | jdate | Required  | NOK  | #203  | 
Yes | jsperiodical |   |   |   |  
Yes | link |   |   |   |  
Yes | lockrow |   |   |   |  
Yes | notes |   |   |   |  
Yes | password |   |   |   |  
  | picklist |   |   |   |  
Yes | radiobutton |   |   |   |  
  | rating |   |   |   |  
Yes | sequence |   |   |   |  
  | slider |   |   |   |  
  | spotify |   |   |   |  
  | tags |   |   |   |  
Yes | textarea | Must have  | OK  |   |  ok, including WYSIWYG
  | thumbs |   |   |   |  
  | time |   |   |   |  
  | timer |   |   |   |  
  | timestamp |   |   |   |  
Yes | total |   |   |   |  
  | user |   |   |   |  
  | usergroup |   |   |   |  
  | viewlevel |   |   |   |  
Yes | yesno | Must have  |   |   |  
  | youtube |   |   |   |  
  | **Form:** |   |   |   |  
  | alphauserpoints |   |   |   |  
  | article |   |   |   |  
Yes | autofill |   |   |   |  
  | clone |   |   |   |  
Yes | comment |   |   |   |  
Yes | confirmation |   |   |   |  
Yes | consent |   |   |   |  
Yes | email |   |   |   | (incl. PDF attachment, send to group) 
  | exif |   |   |   |  
  | ftp |   |   |   |  
  | j2store |   |   |   |  
  | joompush |   |   |   |  
  | juser |   |   |   |  
  | kunena |   |   |   |  
Yes | limit |   |   |   |  
Yes | log |   |   |   |  
  | logs |   |   |   |  
  | mailchimp |   |   |   |  
  | mailgun |   |   |   |  
Yes | notification |   |   |   |  
Yes | paginate |   |   |   |  
  | paypal |   |   |   |  
Yes | php |   | OK  |   | (onLoad, onBefore) working with default settings
Yes | receipt |   |   |   |  
Yes | redirect |   |   |   |  
  | rest |   |   |   |  
  | salesforce |   |   |   |  
  | sms |   |   |   |  
  | stripe |   |   |   |  
  | subscriptions |   |   |   |  
  | twitter |   |   |   |  
Yes | upsert |   |   |   |  
  | zoom |   |   |   |  
  | **List:** |   |   |   |  
  | article |   |   |   |  
Yes | candeleterow |   |   |   |  
Yes | caneditrow |   |   |   |  
Yes | canviewrow |   |   |   |  
Yes | copy |   |   |   |  
Yes | download |   |   |   |  
Yes | email |   |   |   |  
Yes | inlineedit |   |   |   |  
Yes | js |   |   |   |  
Yes | link |   |   |   |  
Yes | listcsv |   |   |   |  
Yes | lockrow |   |   |   |  
Yes | order |   |   |   |  
Yes | php |   | OK  |   | working with default settings 
Yes | php_events |   |   |   |  
Yes | pivot |   |   |   |  
  | radius_lookup |   |   |   |  
  | radius_search |   |   |   |  
Yes | update_col |   |   |   |  
  | webservice |   |   |   |  
  | **Validationrule:** |   |   |   |  
  | akismet |   |   |   |  
Yes | areuniquevalues |   |   |   |  
Yes | emailexists |   |   |   |  
Yes | isalphanumeric |   |   |   |  
Yes | isemail |   |   |   |  
Yes | isgreaterorlessthan |   |   |   |  
Yes | isiban |   |   |   |  
Yes | isnot |   |   |   |  
Yes | isnumeric |   |   |   |  
Yes | isuniquevalue |   |   |   |  
Yes | notempty |   | OK  |   |  ok with default settings
  | openprovider |   |   |   |  
Yes | php |   | OK  |   |  ok with default settings
Yes | regex |   |   |   |  
Yes | specialchars |   |   |   |  
Yes | userexists |   |   |   |  
  | **Visualization:** |   |   |   |  
  | approvals |   |   |   |  
Yes | calendar |   |   |   |  
  | chart |   |   |   |  
  | coverflow |   |   |   |  
Yes | fullcalendar |   |   |   |  
  | fusion_gantt_chart |   |   |   |  
  | fusionchart |   |   |   |  
  | googlemap |   |   |   |  
  | media |   |   |   |  
  | nvd3_chart |   |   |   |  
  | slideshow |   |   |   |  
  | timeline |   |   |   |  


</body>

</html>
