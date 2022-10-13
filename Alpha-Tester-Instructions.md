Hello and welcome. We thank you for helping make Fabrik work for all of us.

During this initial phase we would prefer if you did your testing on a vanilla version of J!4, i.e. not a J!3 upgrade to J!4. We would prefer not to have to deal with upgrade issues just yet, nor complex existing Fabrik applications. We will let you know when we are ready for this.

Prerequisites: PHP8.1 and minimum J4.2. 

Front end testing templates were Cassiopeia and to a lesser extent Helix Ultimate. Admin testing template on Atum. At this time we do not want to get into any issues with other templates.

You can download the current install package [here](https://skurvishenterprises.com/fabrik/dist/pkg_fabrik_4.0alpha1.zip). Please note, this package is in excess of 80MB so you will need to ensure your php_max_upload size is sufficient. See [this stackoverflow posting](https://stackoverflow.com/questions/42731188/php-change-max-file-size-upload) for how to do this. We recommend setting the size to 128M.

Please report any issues, errors, bugs, etc. in the [issues section](https://github.com/joomlahenk/fabrik/issues) of this github repo.

Not all plugins have been tested. Those that have and appear to be working are included in the install package. We ask you to limit your testing to these plugins for now. Below is a list of the plugins that are included:

**Element**: calc, cascadingdropdown**, checkbox, colourpicker**, databasejoin, date, display**, dropdown, field, fileupload**, googlemap**, image**, internalid, jdate, link**, radiobutton**, textarea, user**

**Form**: email, php, redirect

**List**: copy, php

**Cron**: email, php

**Validation**: isemail**, isgreaterorlessthan**, notempty, php

**Visualization**: fullcalendar, googlemap

In addition the Fabrik form and list modules are included.

**NOTE**: Items above denoted with ** are not currently installed when you install the package. The elements zip files are in the package so for the moment unzip the package and install the missing ones manually from the packages folder. Will correct this in alpha2.

Good luck, and once again thank you for helping the Fabrik project.