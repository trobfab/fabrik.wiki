A list of tested plugins, working/not working (link to issues)
Parts which are not mentioned are not tested.
Work in progress...

# Element plugins
## internal id
ok
## jdate
ok
## field
ok
## calc
working: code, placeholders, ajax calc
## dbjoin
working: data-where with placeholders and ajax-update, render dropdown, radio, checkbox (i.e. repeat table build correctly), frontend add/select
## textarea
ok without WYSIWIG and default settings
not working: WYSIWYG, https://github.com/joomlahenk/fabrik/issues/47
## checkbox
working: suboptions, eval populate, frontend add (with/without save additions)
# Validation plugins
## not empty
ok with default settings
## php
ok with default settings
# Form plugins
working with default settings
## php (onLoad, onBefore)
## redirect
# List plugins
working with default settings
## php
## update_col
# Cron plugins
## fabrikcron system plugin
seems to be ok
## email
working: sending a mail per list row with placeholders;
not working: https://github.com/joomlahenk/fabrik/issues/53 (not keeping list selection, it's a general issue, all cron plugins)
# Content plugin