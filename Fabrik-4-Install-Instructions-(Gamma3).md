Hello and welcome. We thank you for helping make Fabrik work for all of us.

**Please note**, at this time the only means for installing Fabrik 4 or for upgrading Fabrik, from F3 to F4 or from an earlier release of F4, is through a package install. J! update is not available.

Instructions updated for **4.0Gamma3**  
   
## Download   
**You can download the current install package here** (https://skurvishenterprises.com/index.php/fabrik-4-gamma3-release). 
Then install via Joomla! Installer.  

Please note, this package is in excess of 60MB so you will need to ensure your php_max_upload size is sufficient. See [this stackoverflow posting](https://stackoverflow.com/questions/42731188/php-change-max-file-size-upload) for how to do this. We recommend setting the size to 128M.
  
## Prerequisites   
PHP8.1 and J!4.2.   
If you are already on J!4.3 see (https://fabrikar.com/forums/index.php?threads/joomla-4-3-and-fabrik-4-gamma3.53810/)   

## Notes on 4.0Gamma3:  
Installing this package may result in 2-3 warnings on missing xml files. These warnings can be safely ignored. They are a result of a change to the library folder structure.

The library names and versions are not yet fixed, but this won't disturb running Fabrik.  

Please check your database structure (System/Maintainace/Database), especially if your site is a J!3/F3 upgrade.  

## General notes:   
Remember, these releases are not official Fabrik 4 production releases. We make no guarantees that they will work completely in your specific case. Please test on a test copy of your site before installing on a production site. If you find any errors please post them in the bugs section of this forum and we will do our best to try and fix them.

We are ready for testing a J!3 upgrade to J!4.  
See [Upgrading-from-fabrik3.10-to-fabrik4](https://github.com/joomlahenk/fabrik/wiki/Upgrading-from-fabrik3.10-to-fabrik4) on how to do the upgrade. **There are important prerequisites documented in this article so please review thoroughly prior to attempting an upgrade.** 

For general hints on custom PHP code in J!4/Fabrik4 see also [Upgrading-from-fabrik3.10-to-fabrik4](https://github.com/trobfab/fabrik/wiki/Upgrading-from-fabrik3.10-to-fabrik4).  

Front end testing templates were Cassiopeia and to a lesser extent Helix Ultimate. Admin testing template on Atum. At this time we do not want to get into any issues with other templates. 

Please report any issues, errors, bugs, etc. in the [Fabrik 4 forum] (https://fabrikar.com/forums/index.php?forums/bugs-issues-suggestions.107/)
For general questions and help please use (https://fabrikar.com/forums/index.php?forums/community-help-users-helping-users.108/)

Not all plugins have been tested. Those that have and appear to be working are included in the install package. Please review the detailed plugin status here: [Plugin Status](https://github.com/joomlahenk/fabrik/wiki/Status-of-plugins)

Once we have created a fix for your issue you can test it following the instructions [here.](https://github.com/joomlahenk/fabrik/wiki/Testing-a-fix)

Good luck, and once again thank you for helping the Fabrik project.