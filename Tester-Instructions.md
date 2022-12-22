Hello and welcome. We thank you for helping make Fabrik work for all of us.

**Please note**, at this time the only means of upgrading Fabrik, from F3 to F4 or from an earlier release of F4, is through a package install. Attempting to update directly from git will fail.

Instructions updated for **Beta4b** 

We are ready for testing a J!3 upgrade to J!4. However we would prefer not to have to deal with complex existing Fabrik applications just yet.
See [Upgrading-from-fabrik3.10-to-fabrik4](https://github.com/joomlahenk/fabrik/wiki/Upgrading-from-fabrik3.10-to-fabrik4) on how to do the upgrade. **There are important prerequisites documented in this article so please review thoroughly prior to attempting an upgrade.** 

For general hints on custom PHP code in J!4/Fabrik4 see also [Upgrading-from-fabrik3.10-to-fabrik4](https://github.com/joomlahenk/fabrik/wiki/Upgrading-from-fabrik3.10-to-fabrik4).  
  
Prerequisites: PHP8.1 and J4.2. 

Front end testing templates were Cassiopeia and to a lesser extent Helix Ultimate. Admin testing template on Atum. At this time we do not want to get into any issues with other templates.

**You can download the current install package here** (https://skurvishenterprises.com/fabrik/downloads/pkg_fabrik_4.0beta4b.zip).  

Please note, this package is in excess of 80MB so you will need to ensure your php_max_upload size is sufficient. See [this stackoverflow posting](https://stackoverflow.com/questions/42731188/php-change-max-file-size-upload) for how to do this. We recommend setting the size to 128M.

**DON'T try to install a zip directly created from GitHub, it's not installable!**

Please report any issues, errors, bugs, etc. in the [issues section](https://github.com/joomlahenk/fabrik/issues) of this github repo.

Not all plugins have been tested. Those that have and appear to be working are included in the install package. Please review the detailed plugin status here: [Plugin Status](https://github.com/joomlahenk/fabrik/wiki/Status-of-plugins)

Once we have created a fix for your issue you can test it following the instructions [here.](https://github.com/joomlahenk/fabrik/wiki/Testing-a-fix)

Good luck, and once again thank you for helping the Fabrik project.