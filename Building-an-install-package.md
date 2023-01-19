In order to build the install package you will need to install Grunt on your system which requires node.js. Instructions for installation are:

Windows: https://www.how2shout.com/how-to/install-grunt-windows-10-8-7.html (I have not tried this)

Ubuntu: https://www.tutorialspoint.com/how-to-install-grunt-on-ubuntu

You will also need two addition grunt addons. The following installs them on linux type systems, the equivalent method for windows is described in the windows grunt install link above.

`$ npm install --save-dev load-grunt-tasks  
$ npm install --save-dev load-grunt-configs`

Once it is installed you can run grunt from the command line in the root directory of your local fabrik repo. Before you run Grunt however make sure the branch you are on has no outstanding changes that have not been committed. The grunt process modifies your repo files with the release number etc which would normally be checked in as part of the release. As we are not ready to make a release you will want to drop al those changes rather than check them in.

Grunt reads the file Gruntfile.js which is in the root directory of the repo. This is the workhorse of the process. Gruntfile.js reads in 2 configuration files located in fabrik_build. 

files-prep.js is a collection of functions used to process the repo files during the build. Mostly these modify a file with the current release number which you entered during the build process (you are prompted for these when you run Grunt), and copies the local repo files into the fabrik_build/output directory. Creating zips etc. You should not need to edit/change this file.

build-config.js is basically a lot of definitions that Gruntfile.js uses to determine what to build. This file will need editing explained further.
Before building if you have changed any javascript files, you will need to create their minified equivalent. Again, make sure you have no uncommitted changes. Make note of which javascript files have changed. Run grunt with the js option, i.e. "grunt js". This will go through and create new minified versions of all javascript files. Once this process is complete, commit the new versions of the javascript files that had changed. Then, reset your repo to drop all the other modified javascript files. You can then proceed to the actual build. Note: you may also go through this process to update minified javascript files before the build so that the updated minified files are in the repo. If you do this then it is not necessary to run the grunt js before building.

The build process starts by modifying all of the files with the current release number, copyright, etc. Many of these details are defined in the Gruntfile.js under the prompt section. At present I have hard coded them so you can simply keep hitting enter during the initial build process and let it take the defaults. After modification it copies all the files into the fabrik_build/output for further processing.

The system then proceeds to build the package by zipping each of the components, modules, plugins etc into their install packages, then it creates three output packages in fabrik_build/output. One package is the package that would be released to the masses to download and install. It has a subset of all of the plugins. The second package is the kitchen sink package which includes all of the plugins. The sink package is much too big for most systems to install. It was left to the individual user to do a github update to get the missing plugins. The third package is a library package. Some libraries not part of the production package, again it is assumed a user would update from github to get these.

After installing the production package you can install the individual plugins from the sink package as you need them. You will find these packages in fabrik_build/output/pkg_fabrik_sink/packages.

As we are in test mode an even more limited number of plugins are being included in the production package. The list of these can be found in fabrik_build/build-config.js file under the section corePackageFiles. If you wish another plugin to be included in the core package move it from the commented section to the list above so it is not commented out, then run your build.

Also note: If you add plugins to the package you will need to update administrator/components/com_fabrik/pgk_fabrik.xml to install the package during the installations.

After you have completed the build you will done one of 2 things. Either reset your branch to remove all the changes to the files (release etc) or you will commit all these changes so that the new release is in the files in git. For now until the package is ready for prime time we should reset the branch to drop all of these changes. This is whay above I noted you should start in the branch with no changed files, otherwise you will lose these changed when you reset.