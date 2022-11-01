## Fabrik 4.0 requirements. ##

* Joomla 4.2
* PHP 8.1 

If you are upgrading please mention it in any issue (add the corresponding label) and test if it's also an issue in a vanilla J!4/F4 installation.

## Things that users should check before they do their upgrade.

Review the list of [Backward Compatibility Issues](https://docs.joomla.org/Potential_backward_compatibility_issues_in_Joomla_4) . As long as you are J3.10+ you must make these adjustments prior to upgrading to J4.

Element advanced php code needs to have proper namespace use statements such as use Joomla\CMS\Factory; There is no guarantee any of the J prefixed classnames will work. Placing use statements in eval'ed code has been tested on php 8.1.

If you have installed any plugin(s) that create additional database table(s), then check if these table(s) are available in the J!3 database. You will need phpMyAdmin for that. The table(s) and columns in the table(s) for a plugin that you installed, may not be created if you did not use the plugin i.e. stored a record. So make sure you used these plugins or uninstall them before you do the upgrade. You will not be able to install fabrik 4 if a table or a column for a plugin is missing. Currently the following plugins create additional tables: 
* Element plugins: rating, sequence, thumbs.
* Form plugins: comment, consent, log, notification, subscriptions

The bootstrap classes have changed for BS5, however, we have added code to transpose your existing classes, either input-xx, spanx or col-md, to the new classes on the fly so you do not need to change them prior to upgrading. Also, whenever you edit an element that has a bootstrap class associated with it, it will be updated on save to the new class.

## Steps to upgrade

1. Use a copy of your live site for testing. Make sure to open and re-save your Fabrik connection in your site copy.
1. In J!3 go to extensions -> manage -> search for fabrik -> (make sure you selected 'All' in the limit box on the right) and disable all.
1. Before you can upgrade J!3 to J!4 you must be at the most current version of J!3, so upgrade J!3 if you need to.
1. Upgrade to J!4: Change to joomla next. The compatibility check will find fabrik issues (mostly plugins), upgrade anyway. 
1. Live update: J!3 will be upgraded to J!4. After upgrade J!4 reports database warnings and errors. These will be repaired when fabrik4 is installed.
1. Install Fabrik4 from the install package. Do not attempt to upgrade Fabrik via the J! updater. This will take some time.
1. In J!4 go to system-> manage -> extensions and only enable fabrik version 4.x plugins you need to use for your application. **Leave all fabrik version 3.10 (or lower) extensions and plugins disabled, because they may not work, are not supported and may cause warnings or errors.** 

## After upgrading

If you used a template before that was based on Protostar and BS2.3.2, this may no longer work as expected on J!4.x.
You need to use Casiopeia or any other compatible template for J!4.x.

If you created custom views in components/views/list, components/views/form or components/views/details, these may no longer work on Fabrik4.x.
You need to update you custom views according to the default bootstrap.