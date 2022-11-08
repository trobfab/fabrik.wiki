As we fix issues we may ask you to test the fix, or you will want to update your system with the fix until such time as the fix is released in a package. The easiest way to do this is to copy the changed files to your system.

We assume that you know how to edit/change files on your system. If you do not then you need to figure that out before you go any further.

1. To get started you need to find the PR(s) (Pull Request) that fixed your problem (sometimes it may be multiple PRs). Usually there will be a link to the PR in the issue. If it is, simply click on it to open the PR. If it is not in the issue then click on the Pull requests link in the horizontal menu above. It is likely the PR has been merged already so in the column header line click on the word closed. Now scan down to find the PR for your issue and open it. 
1. With the PR open, click on the Files changed tab. 
1. For each changed file got to the far right of the line showing the file path and click on the three horizontal dots. Select Show file. 
1. Once the file opens look for the copy raw contents button to the far right of the header immediately above the code. Click on this button. You now have the updated contents of the file. 
1. Using whatever process you use to change the files on your host system replace the contents of the file on your host with the contents in the copy buffer and save the changes.
1. Repeat for each file that was changed by the PR.  

This process does not work that well for minified javascript files. To test a change to a javascript file update the non-minified file and then turn on fabrik debug. In the admin interface go to the Fabrik Home page. Click on the Options button, then the Debug tab, and select Debug JS from the dropdown. Save the changes then test the issue to see if it has been resolved. The minified version of the javascript file will be in the next release.