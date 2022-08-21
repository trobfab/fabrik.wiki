This shall just be a repository of things that users should check before they do their upgrade.

Review the list of [Backward Compatibility Issues](https://docs.joomla.org/Potential_backward_compatibility_issues_in_Joomla_4) . As long as you are J3.10+ you must make these adjustments prior to upgrading to J4.

Element advanced php code needs to have proper namespace use statements such as use Joomla\CMS\Factory; There is **no guarantee** any of the J prefixed classnames will work. Placing use statements in eval'ed code has been tested on **php 8.1**.

Make sure all tables for the plugins that are using table(s) are available in the J!3 database. You will need phpMyAdmin for that. The table(s) for a plugin that you installed, may not be created if you did not use the plugin i.e. stored a record. You will not be able to install fabrik 4 if a table for a plugin is missing.

Review and update all elements for correct bootstrap classes as they have changed. input-?? will be transposed by the system. col-md and span will also be transposed to equivalent col-sm values, but, if you edit an element and used one of those then element will likely save with col-sm-1 unless you choose a new col-sm value.