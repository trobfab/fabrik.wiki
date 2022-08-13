1. In J!3 goto administrator/components/com_fabrik/sql/updates/mysql and remove all *.sql files. Then add an empty sql file with the name 3.10.sql. So now you should have only the empty file 3.10.sql in that folder
1. In J!3 goto extensions -> manage -> search for fabrik -> (make sure you selected 'All' in the limit box on the right) and disable all
1. Upgrade to J!4. The compatability check will find fabrik issues (mostly plugins), upgrade anyway.
1. Install fabrik4
1. In J!4 goto extensions -> manage -> search for fabrik -> enable at least: fabrik-admin, fabrik-package, fabrik-library, fabrik-system and plugins field, internal-id, jdate
