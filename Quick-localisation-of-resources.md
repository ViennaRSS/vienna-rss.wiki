# Quick localisation of resources
## Creating localised nibs
The following example is for generating a French language version of GeneralPreferences.nib from a master English version using the existing French GeneralPreferences.strings file. Make sure you have updated the translated strings file before running the following command so that the new .nib contains the localised text.

    ibtool --strings-file fr.lproj/GeneralPreferences.strings --write fr.lproj/GeneralPreferences.nib en.lproj/GeneralPreferences.nib

You can use a simple shell for loop to run this command for every language in Vienna's lproj directory.

## Exporting a strings file from an existing nib
Run the following command:

    ibtool --export-strings-file file.strings file.nib

## Notes
This is a quick and dirty method for localising resources. There is a script in the lproj directory called "i18n.sh" which does a lot of this and more. 
Once Vienna is able to modernise the code base and abandon Mac OS X 10.6 and 10.7, we can enable Base Internationalisation which lets you have a single nib and multiple strings files in the project and at run time it selects the most appropriate strings file to apply.