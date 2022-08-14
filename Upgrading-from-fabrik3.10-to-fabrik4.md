1. Use a copy of your live site for testing. Make sure to open and re-save your Fabrik connection in your site copy.
1. In J!3 go to administrator/components/com_fabrik/sql/updates/mysql and remove all *.sql files. Then add an empty sql file with the name 3.10.sql. So now you should have only the empty file 3.10.sql in that folder.
1. In J!3 go to extensions -> manage -> search for fabrik -> (make sure you selected 'All' in the limit box on the right) and disable all.
1. Upgrade to J!4: Change to joomla next. The compatibility check will find fabrik issues (mostly plugins), upgrade anyway. 
1. Live update: J!3 will be upgraded to J!4. After upgrade J!4 reports a database warning: Database version 3.6.1 does not match manifest version 3.10. This will be repaired when fabrik4 is installed.
1. Install fabrik4. 
1. In J!4 go to extensions -> manage -> search for fabrik -> enable at least: fabrik-admin, fabrik-package, fabrik-library, fabrik-system and plugins field, internal-id, jdate and any other plugin that you are using. Enable only fabrik 4.0 installed plugins, fabrik 3.10 plugins may not work, are not supported and may cause warnings or errors.
