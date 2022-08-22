This shall just be a repository of things that users should check before they do their upgrade.

Review the list of [Backward Compatibility Issues](https://docs.joomla.org/Potential_backward_compatibility_issues_in_Joomla_4) . As long as you are J3.10+ you must make these adjustments prior to upgrading to J4.

Element advanced php code needs to have proper namespace use statements such as use Joomla\CMS\Factory; There is **no guarantee** any of the J prefixed classnames will work. Placing use statements in eval'ed code has been tested on **php 8.1**.

Make sure all tables for the plugins that are using table(s) are available in the J!3 database. You will need phpMyAdmin for that. The table(s) for a plugin that you installed, may not be created if you did not use the plugin i.e. stored a record. You will not be able to install fabrik 4 if a table for a plugin is missing.

The bootstrap classes have changed for BS5, however, we have added code to transpose your existing classes, either input-xx, spanx or col-md, to the new classes on the fly so you do not need to change them prior to upgrading. Also, whenever you edit an element that has a bootstrap class associated with it, it will be updated on save to the new class.