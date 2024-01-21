Below is the changelog for changes to the fabrik codebase. Changes are listed in Chronological order, newest to oldest. Bolded items are major release points.  

For the status of the latest release etc. see [Fabrik 4 for Joomla4.2+ Announcements](https://fabrikar.com/forums/index.php?forums/announcements.106/)



2024-01-21 Improve Fabrik Home: show version and useful links   
2024-01-21 [Forum #54304](https://fabrikar.com/forums/index.php?threads/consent-form-plugin-missing-raw.54304/) Consent: use raw userID (thx lcollong)   
2024-01-20 [Forum #54303](https://fabrikar.com/forums/index.php?threads/sequence-element-problem.54303/) Store default NOW() for date_created in sequence element   
2024-01-20 [Forum #54300](https://fabrikar.com/forums/index.php?threads/how-to-get-groupid.54300/) Add groupModel to form php eval variables   
2024-01-19 Textarea: remove TinyMCE version check >4 (will break JCE >2.9.54)   
2024-01-19 [Forum #54260](https://fabrikar.com/forums/index.php?threads/pdf-with-filter-over-field.54260) Fix "filter under headings" showing up in PDF   
2024-01-19 [Forum #54253](https://fabrikar.com/forums/index.php?threads/smart-search-indexing-fails.54253) Skip content plugin in smart search indexer context   
2024-01-01 [Forum #54271](https://fabrikar.com/forums/index.php?threads/untranslated-language-string.54271/) Fix language translations in form limit plugin  
2023-12-17 [Forum #54148](https://fabrikar.com/forums/index.php?threads/cant-delete-record-in-list-view-div-template.54248/) Fix item-Id setting in fabrik-bootstrap-grid.php (div template)   
2023-12-14 [Forum #54132](https://fabrikar.com/forums/index.php?threads/jdate-plugin-when-using-local-time.54132/) Catch "j" format in jdate (not working in form view)         
2023-11-22 [Forum #54204](https://fabrikar.com/forums/index.php?threads/advanced-search-does-not-work-with-fabrik-4-0-zeta-and-joomla-5.54204) Fix deprecated J! function calls in Partial/Pdf (breaking in J!5)   
2023-11-14 Fix (again) Add Group icon for repeat groups with table layout and min=0   
2023-11-11 [Forum #54175](https://fabrikar.com/forums/index.php?threads/deprecated-htmlspecialchars-passing-null-to-parameter-1-string-of-type-string-is-deprecated.54175/) Fix deprecated warnings in Field, InternalId & Jdate element plugins  
2023-11-10 [Forum #54186](https://fabrikar.com/forums/index.php?threads/missing-js-folder-in-site-components-com_fabrik.54186/) Add com_fabrik/js folder for custom JS   
 2023-11-06 [Forum #53833](https://fabrikar.com/forums/index.php?threads/error-after-upgrading-to-fabrik4-gamma3.53833/) Expose the data array to the eval functions of databasejoin element  
2023-11-05 [Forum #54179](https://fabrikar.com/forums/index.php?threads/thumbs-not-working-on-detail-view-j-4-4-0-fabrik-4-0-zeta.54179/) Fix thumbs element details view   
2023-11-05 [Forum #54183](https://fabrikar.com/forums/index.php?threads/csv-export-over-menu-not-working.54183/) Removed CSV as a menu item type  
2023-11-05 [Forum #54165](https://fabrikar.com/forums/index.php?threads/timestamp-element-error.54165/) Fix Timestamp element saves as local/utc and update on edit  
2023-11-04 [Forum #54174](https://fabrikar.com/forums/index.php?threads/deprecated-creation-of-dynamic-property-plgfabrik_elementinternalid.54174) Deprecated warnings with PHP 8.2    
2023-11-01 [Forum #54169](https://fabrikar.com/forums/index.php?threads/update-col-plugins-has-issues-with-date.54169/) update_col.php: fix issue with elements with Range filter   
2023-11-01 [Forum #54156](https://fabrikar.com/forums/index.php?threads/imagick-lib-does-not-work-with-f4.54156/) fix duplicate HTMLHelper call for Imagick   
   
**[2023-10-22 4.0 Zeta Release](https://skurvishenterprises.com/index.php/fabrik-4-zeta-release)**  
2023-10-22 [Forum #54149](https://fabrikar.com/forums/index.php?threads/form-apply-button-directs-to-site-main-template-instead-of-cassiopeia.54149/) Fix missing Itemid on Apply     
2023-10-22 [Forum #54097](https://fabrikar.com/forums/index.php?threads/fileupload-delete-button-not-working-if-form-layout-is-bootstrap_tabs.54097/) Fileupload delete in bootstrap_tabs   
2023-10-21 [Forum #54143](https://fabrikar.com/forums/index.php?threads/repeatable-group-issue-once-adding-a-row.54143/) Fix usergroup list view   
2023-10-21 Don't apply default values in existing records (e.g. empty dates)   
2023-10-21 Fix bootstrap_tabs BS5 selectors  
2023-10-20 Allow installation on Joomla 5   
2023-10-20 Fix Admin modules  
2023-10-20 Add admin groups order default   
2023-10-19 [Forum #54144](https://fabrikar.com/forums/index.php?threads/email-form-plugin-attachment-part-eval-tooltip-not-aligned-with-real.54144) Add $this->data and $formModal to the call to attachments eval.  
2023-10-19 Workaround for J!4.4.0 issue which breaks the time picker if 24h enabled (always show week numbers)   
2023-10-17 [Forum #54132](https://fabrikar.com/forums/index.php?threads/jdate-plugin-when-using-local-time.54132/) Fix jdate applying timezone to store as local.  
2023-10-17 [Forum #54134](https://fabrikar.com/forums/index.php?threads/timestamp-element-update-on-edit-no.54134) Fix timestamp update on edit logic.  
2023-10-17 [Forum #54106](https://fabrikar.com/forums/index.php?threads/list-and-form-list-in-backend-loose-the-order-set.54106) Fixed the ordering sticky for lists, forms, etc in the admin.  
2023-10-13 [Forum #54118](https://fabrikar.com/forums/index.php?threads/user-input-blocked-on-form-list-load.54118) Block user input only on the action buttons.  
2023-10-04 [Forum #54108](https://fabrikar.com/forums/index.php?threads/adding-aws-library-to-fabrik-4-epsilon.54108) Added AWS to the vendor libraries.  
2023-10-02 [Forum #54119](https://fabrikar.com/forums/index.php?threads/fileupload-element-fatal-error.54119) Fix count error after deleting ajax-max-1 file   
2023-09-24 Slider element: fix background class for value in form    
2023-09-21 [Forum #54108](https://fabrikar.com/forums/index.php?threads/auto-complete-filter-type-on-user-element-doesnt-work.54088) Fixed filter type on user  
2023-09-15 [Forum #54094](https://fabrikar.com/forums/index.php?threads/drag-and-drop-button-image-on-sortable-repeatable-group.54094) Fix form repeat group order icon   
2023-09-10 Fix list email plugin addressbook multiselect (old F3 issue)   
2023-09-02 Variable names in usergroup element   
2023-08-29 [Forum #54072](https://fabrikar.com/forums/index.php?threads/epsilon-birthday-plugin-fails-to-store.54072/) Fix birthday element not storing since Epsilon;    
2023-08-23 [Forum #54050](https://fabrikar.com/forums/index.php?threads/unable-to-display-user-form-for-edit.54050/#post-282679) log form: fix Date() call     
2023-08-20 [Forum #54026](https://fabrikar.com/forums/index.php?threads/unable-to-create-admin-list-module.54026/#post-282588) content plugin, load frontend language file also in backend   

   
**[2023-08-15 4.0 Epsilon Release](https://skurvishenterprises.com/index.php/fabrik-4-epsilon-release) (After installing Epsilon please install the birthday plugin fix** [plugin-birthday-2023-08-29.zip](https://fabrikar.com/forums/index.php?attachments/plugin-birthday-2023-08-29-zip.20889/))  
2023-08-14 PHP8.2 Support for MPDF  
2023-08-13 Fix list "Group by" not storing selected element   
2023-08-13 Fix usergroups showing values in list view   
2023-08-12 Added the form articles and upsert plugins, added the specialchars validation plugin  
2023-08-12 Fix error if storing empty birthday with "Save empty as Null"=no   
2023-08-11 [Forum #53988](https://fabrikar.com/forums/index.php?threads/how-to-circumvent-the-fullcalendar-label-issue.53988), [Forum #53761](
https://fabrikar.com/forums/index.php?threads/label-element-for-fullcalendar-vis.53761) fullcalendar.php: show label of a dbjoin "title" element, not value   
2023-08-11 [Forum #53974](https://fabrikar.com/forums/index.php?threads/joomla4-fabrik4-php-validation-setmessage-call-to-undefined-method-error.53974) php validation: enable access to ->setMessage()  
2023-08-11 form.js: Fix inject groupAdd icon position in repeat group table layout    
2023-08-11 Improve quickicon AdminModule layout   
2023-08-11 OldDate: If alwaysToday and element is readonly show last stored value (like in list view an F3)   
2023-08-11 [Forum #53994](https://fabrikar.com/forums/index.php?threads/databasejoin-element-add-option-in-front-end-causing-problems.53994/), [Forum #53983](https://fabrikar.com/forums/index.php?threads/solved-databasejoin-frontend-select-fails-to-insert-the-value-when-render-as-set-to-auto-complete.53983/) Fix dbjoin frontend add and select issues for dropdown, auto-complete, radio   
2023-08-10 Fix jdate filter BS5  
2023-08-10 Improve Advanced search layout, don't display a value field if element is "please select", fix spinning loader for 'please select'  
2023-08-09 [Forum #54030](https://fabrikar.com/forums/index.php?threads/add-option-in-frontend-breaks-the-column-layout-in-form.54030/) Use BS5 class text-end for repeat-group buttons in bootstrap and bootstrap_tabs   
2023-08-04 Several deprecated fixes   
2023-08-04 [Forum #53960](https://fabrikar.com/forums/index.php?threads/fabrik-visualization-slideshow-resolved.53960/#post-282098) mootools-core.js: catch undefined parameter in computePosition  
2023-08-04 [Forum #53880](https://fabrikar.com/forums/index.php?threads/missing-file-components-com_fabrik-libs-mediabox-advanced-loading-light-gif.53880/) Copy loading-light.gif   
2023-08-04 [Forum #54000](https://fabrikar.com/forums/index.php?threads/comment-plugin-local-commenting-not-working.54000) Fix comment table definition (timestamp needs default current_timestamp()), fix deprecated trim on null   
2023-08-03 [Forum #53997](https://fabrikar.com/forums/index.php?threads/list-pagination-controls-colours.53997/) Remove Fabrik pagination link styling conflicting with Cassipeia/Atum  
2023-07-27 [Forum #53976](https://fabrikar.com/forums/index.php?threads/jdate-element-nulls-out-in-database-when-saved-from-an-edit-form-if-read-only.53976/) Fix non-editable jdate overriding existing date with NULL   
2023-07-27 [Forum #53981](https://fabrikar.com/forums/index.php?threads/buggy-form-plugins.53981/) Fix typos in log and notices form plugin  
2023-07-17 [Forum #53966](https://fabrikar.com/forums/index.php?threads/fabrik-search-plugin.53966/) route.php not existing in J!4, not necessary for "old" com_search-j4-adapted   
2023-07-14 [Forum #53964](https://fabrikar.com/forums/index.php?threads/error-after-update-to-4-delta.53964/) Fix missing variables in list php eval    
2023-07-05 Set the doctype to partial for the list selection modal.   
2023-07-05 [Forum #53947](https://fabrikar.com/forums/index.php?threads/deprecated-mb_strtolower-on-search.53947/ ) listfilter.php: fix deprecated null in strtolower   
2023-07-04 Some layout fixes in fabrik-element-field-form.php and form-php-plugin  
2023-07-02 [Forum #53943](https://fabrikar.com/forums/index.php?threads/solved-fabrik-content-plugin-elements-not-working.53943/) Fixed content plugin "You are trying to embed an element..." error   
2023-06-29 [Forum #53921](https://fabrikar.com/forums/index.php?threads/decimal-fields.53921) Fixed: force to float only after unnumberFormat a formatted int/decimal field   
2023-06-26 Add article form plugin  
2023-06-23 Save the form groups even if we do not record the form data in the database  
2023-06-23 list.php: add BS5 class for condensed table   
2023-06-22 [Forum #53921](https://fabrikar.com/forums/index.php?threads/decimal-fields.53921/) Fixed store empty int/decimal values as NULL even if number format is enabled   
2023-06-22 [Forum #53923](https://fabrikar.com/forums/index.php?threads/importing-csv-file-fails.53923/) Fixed create list via CSV import + deprecated trim param warning   
2023-06-21 Fixed form autofill.js (Cannot read properties of undefined (reading 'element') li 204)  
2023-06-19 Fixed getting the BS Tab for element JS, the markup changed with BS5  
2023-06-12 [Forum #53893](https://fabrikar.com/forums/index.php?threads/pdf-problem-j4-3-f4d-php-8-1.53893/) Add Itemid to PDF links to avoid pagination/filter issues with multiple menu items calling the same list.    
2023-06-05 Added formData to the php validation plugin  
2023-06-05 Fixed deprecated null param in image.php   
2023-06-04 Added the picklist element with BS5 markup  
2023-06-03 [Forum #53889](https://fabrikar.com/forums/index.php?threads/solved-buttons-in-dropdown-element-in-delta-f4.53889) Missing buttons in dropdown element admin  
2023-06-03 Missing $db declaration in uninstall script  
  

**[2023-06-01 4.0 Delta Release](https://skurvishenterprises.com/index.php/fabrik-4-delta-release)**  
2023-06-01 Fixed library version numbers   
2023-06-01 Include the Cron geocode plugin  
2023-06-01 Revised sql update files to ensure they run on install  
2023-06-01 Installation library warnings  
2023-06-01 [Forum #53856](http://fabrikar.com/forums/index.php?threads/list-pdf-error.53856/#post-281401) mPdf NullLogger error  
2023-05-31 [Forum #53870](https://fabrikar.com/forums/index.php?threads/weird-behaviour-of-some-databasejoin-elements-in-back-end.53870/) Fix HTML chars in dropdown lists   
2023-05-31 [Forum #53876](https://fabrikar.com/forums/index.php?threads/in-a-form-php-plugin-elementid-elementmodel-getid-does-not-work-anymore.53876/) Add formModel and elementModel to php-eval in form php plugin (onElementCanView,onElementCanUse,onElementContainerClass)   
2023-05-26 [Forum #53872](https://fabrikar.com/forums/index.php?threads/joined-repeatable-list-form-calc-problems.53872),[Forum #53819](https://fabrikar.com/forums/index.php?threads/ajax-calc-in-repeated-group.53819) Fix calc and CDD elements in repeat groups   
2023-05-24 [Forum #53870](https://fabrikar.com/forums/index.php?threads/weird-behaviour-of-some-databasejoin-elements-in-back-end.53870/) Fix tooltip showing parent/child ids in element listing   
2023-05-18 [Forum #53855](https://fabrikar.com/forums/index.php?threads/small-css-trick.53855/) Fix alert image position in ajax validation error message    
2023-05-15 [Forum #53854](https://fabrikar.com/forums/index.php?threads/update_col-list-plugin.53854/) update_col.php: more Php:eval vars ($update)   
2023-05-13 [Forum #53851](https://fabrikar.com/forums/index.php?threads/js-error-on-radiobuttons-rendered-as-buttons-grouped.53851/) Fix JS error "undefined (reading '_getSubElements')"   
2023-05-13 [Forum #53852](https://fabrikar.com/forums/index.php?threads/unwanted-list-heading-buttons-when-hide-checkbox-selected.53852/) Improve list action heading display   
2023-05-11 [Forum #53736](https://fabrikar.com/forums/index.php?threads/end-of-row-not-properly-set-for-repeat-row-with-multi-colomns.53736/) Fix multi col repeat groups   
2023-05-10 [Forum #53844](https://fabrikar.com/forums/index.php?threads/import-list-csv-frontend.53844/) Force loading #_fabrik_lists from J!DB on frontend import   
2023-05-09 Fix Php::Eval params for list listcsv plugin (undefined method PlgFabrik_ListListcsv::getFormModel); Fix auto_detect_line_endings is deprecated   
2023-05-08 [Forum #53846](https://fabrikar.com/forums/index.php?threads/php-validation-condition-does-not-work-on-elements-value.53846/) validation_rule.php: add $data to Php::Eval vars   
2023-05-08 [Forum #53845](https://fabrikar.com/forums/index.php?threads/more-deprecated-warnings.53845/) Deprecated in facetedlinks   
2023-05-07 [Forum #53841](https://fabrikar.com/forums/index.php?threads/solved-incorrect-integer-value-on-csv-import.53841/) Set "empty"=null and force int and dec values to numeric to avoid 'Store row failed: Incorrect integer value: '' for column...'   
2023-05-07 [Forum #53842](https://fabrikar.com/forums/index.php?threads/condition-fails-on-email-form-plugin.53842/) plugin.php: add formModel to condition Php::Eval  
2023-05-06 [Forum #53839](https://fabrikar.com/forums/index.php?threads/element-view-on-new-record-creation.53839/) element.php: php8 fix for default value if readonly     
2023-05-05 [Forum #53789](https://fabrikar.com/forums/index.php?threads/fileupload-fabrikdateempty-access-image.53789/) Fileupload: fabrikDataEmpty and access image   
2023-05-05 [Forum #53825](https://fabrikar.com/forums/index.php?threads/seterror-in-juser-plugin-if-email-are-disabled-in-the-main-site-config.53825/) Fix juser message if mailing is disabled   
2023-05-04 [Forum #53837](https://fabrikar.com/forums/index.php?threads/error-log-fabrik.53837/) J!4.3 _registry notice   
2023-05-01 [Forum #53831](https://fabrikar.com/forums/index.php?threads/some-depricated-warnings.53831/) Deprecated warning birthday   
2023-04-27 [Forum #53823](https://fabrikar.com/forums/index.php?threads/custom-class-helper-not-initialized.53823/) Re-add initialization of custom helpers __initStatic   
2023-04-20 [Forum #53804](https://fabrikar.com/forums/index.php?threads/issues-with-the-enhanced-dropdowns-wip.53804/) Fix serveral enhanced dropdown etc. issues   
2023-04-19 [Forum #53734](https://fabrikar.com/forums/index.php?threads/dropdown-element-does-not-handle-datatype-int-and-not-showing-labels.53734/) Dropdown element can handle int column for value   
2023-04-19 [Forum #53809](https://fabrikar.com/forums/index.php?threads/after-update-to-joomla-4-3-0-do-not-use-the-fabrik-backend-admin.53809/) Fix missing classes/43/ for J!4.3   
2023-04-16 [Forum #53797](https://fabrikar.com/forums/index.php?threads/grouped-list-icon-not-toggling.53806/#post-281097) Fix list group-heading collapse/expand icons  
2023-04-13 [Forum #53793](https://fabrikar.com/forums/index.php?threads/sorting-arrows-missing.53793/) Fix list order icons      
2023-04-11 [Forum #53788](https://fabrikar.com/forums/index.php?threads/frabik-transcription-error.53788) Fix typo in it-IT  
2023-04-08 [Forum #53780](https://fabrikar.com/forums/index.php?threads/schedules-task-error.53780/) Fix Cron "Field 'created' doesn't have a default value"   
2023-04-03 [Forum #53774](https://fabrikar.com/forums/index.php?threads/tabbed-list-layout.53774/) Fix tabbed list layout  
2023-03-31 Fix 'Array to string conversion in … Pdf\HeadRenderer.php on line 239' warning during backend PDF creation  
   

**[2023-03-31 4.0Gamma3 Release](https://skurvishenterprises.com/index.php/fabrik-4-gamma3-release)**    
2023-03-29 [Forum #53766](https://fabrikar.com/forums/index.php?threads/google-maps-visualisation-fatal-error-on-deactivation.53766/) Fix controller/visualizations getModel call   
2023-03-27 [Forum #53760](https://fabrikar.com/forums/index.php?threads/deprecated-mb_strtolower-on-search.53760/) [Forum #53758](https://fabrikar.com/forums/index.php?threads/deleting-record-from-list-loading%E2%80%A6-spinner-does-not-clear-no-page-refresh.53758/) Fix deprecated null params mb_strtolower and json_decode     
2023-03-27 [Forum #53748](https://fabrikar.com/forums/index.php?threads/code-submission-element-databasejoin-php-deprecation-2262.53748/) Fix dbjoin deprecated trim on NULL  
2023-03-25 Fix cron_php eval parameters   
2023-03-22 [Forum #53754](https://fabrikar.com/forums/index.php?threads/model-null-in-list-php_events-plugins.53754/) List php_events: add $model to eval vars   
2023-03-22 Content plugin: fix deprecated issues, improve debug reporting   
2023-03-20 [Forum #53752](https://fabrikar.com/forums/index.php?threads/formmodel-null-in-form-onbeforeprocess-plugins.53752) Add variables to Php::Eval also in case of additional php-file  
2023-03-20 [Forum #53751](https://fabrikar.com/forums/index.php?threads/fabrik-creates-isue-with-login-redirect-from-login-form.53751/) Run backend template overrides only on Fabrik   
2023-03-19 Fix Deprecated: Passing null to parameter #2 ($replace)... in Worker.php on line 759   
2023-03-19 [Forum #53749](https://fabrikar.com/forums/index.php?threads/email-to-eval-access-data.53749/) Fix eval/thisVar in several plugins   
2023-03-18 [Forum #53743](https://fabrikar.com/forums/index.php?threads/cant-create-elements-field-default-doesnt-have-a-default-value-error.53743/) Set #_elements.default nullable also on update   
2023-03-18 [Forum #53737](https://fabrikar.com/forums/index.php?threads/cdd-code-submission.53737/) Improve CDD error logging   
2023-03-17 [Forum #53741](https://fabrikar.com/forums/index.php?threads/0-class-fabrikworker-not-found.53741/page-2#post-280841) Fix issue on Windows systems and J! root folder starting with a number   
2023-03-12 [Forum #53731](https://fabrikar.com/forums/index.php?threads/list-view-uncaught-typeerror-is-not-a-function.53731/) Use explicit jQuery in blockuserinput.js   
2023-03-09 [Forum #53668](https://fabrikar.com/forums/index.php?threads/list-filter-layout-for-above-date-between-element-is-offset.53668/) Improve (j)date range filter layout (BS5 and accessibility)   
2023-03-07 Fix email list plugin   
2023-03-06 [Forum #53711 etc](https://fabrikar.com/forums/index.php?threads/caneditrow-php-fixed-deprecated-warning-messages.53711/) Fix deprecated warnings in list can-edit/delete/view-row plugins (thx pastvne)    
2023-03-06 Fix new lib structure in list email + form sms plugin     
2023-03-06 [Forum #53717](https://fabrikar.com/forums/index.php?threads/issue-with-old-menu-items-the-requested-page-cant-be-found.53717/) Catch outdated or wrong segments in router  
2023-03-05 [Forum #53712](https://fabrikar.com/forums/index.php?threads/cdd-advanced-eval-options-code-using-data-or-formmodel.53712/) Include $data in databasejoin and CDD AdvancedEval params     
2023-03-05 [Forum #53707](https://fabrikar.com/forums/index.php?threads/warning-undefined-variable-form.53707/) Fix $form warning in backend menu and module editing (and add fix for J!4.2.8)  
2023-03-01 Fix typo in thumbs element. For updating the thumbs element see (https://fabrikar.com/forums/index.php?threads/fabrik-4-gamma2-now-available-for-download.53699/)   
   
**2023-02-28 4.0Gamma2 Release**  
2023-02-27 Fix version check in thumbs element  
2023-02-27 Update Getid3 lib   
2023-02-27 Fix a typo in comment form plugin  
2023-02-27 Improve error reporting on storing meta data   
2023-02-27 New library structure; fix "DOMPDF not found"     
   
**2023-02-25 4.0Gamma1 Release**  
2023-02-24 [Forum #53682](https://fabrikar.com/forums/index.php?threads/repeat-elements-in-form-add-delete-group-labels-and-sticky-labels.53682/) Repeat group button layout    
2023-02-23 [Forum #53685](https://fabrikar.com/forums/index.php?threads/ajaxified-calc-field.53685/) Missing string initialisation in case of ajax_calc   
2023-02-23 [Forum #53684](https://fabrikar.com/forums/index.php?threads/double-slash-or-not-thats-the-question.53684/) revert need for double backslash in date/jdate 'getAllowedPHPDates'  
2023-02-22 [Forum #53593](https://fabrikar.com/forums/index.php?threads/12-arguments-are-required-2-given.53593/) escape % in calc element code before logging, so sprintf in logEval won't break with' x arguments required, y given
   
**2023-02-22 4.0Gamma Release**   
2023-02-21 Removed all calls to the PHP eval function. We now create a class to wrap the code. This isolates Fabrik code from any clash with user supplied code  
2023-02-21 [Forum #53674](https://fabrikar.com/forums/index.php?threads/textarea-wysiwyg-editor-sizing.53674/) Textarea WYSIWYG sizing   
2023-02-19 [Forum #53660](https://fabrikar.com/forums/index.php?threads/list-buttons-rendered-as-dropdown-not-critical.53660/) [Forum #53664](https://fabrikar.com/forums/index.php?threads/fabrik-list-views-always-have-horizontal-scrollbars-when-using-ja-simpli-template.53664/) Remove autoscrolling of wide lists  
2023-02-19 [Forum #53666](https://fabrikar.com/forums/index.php?threads/list-pagination-end-next-button-issue.53666/) Stop "cycling" of pagination next button   
2023-02-16 [Forum #53660](https://fabrikar.com/forums/index.php?threads/list-buttons-rendered-as-dropdown-not-critical.53660/) Layout enhancement for listactions as dropdown  
2023-02-16 [Forum #53665](https://fabrikar.com/forums/index.php?threads/add-row-when-exception-is-thrown-no-new-row-created-j-message-text-says-it-did.53665/) Throw error, not a system error message + false success "Record added/updated" in case of failed "store row to DB"  
2023-02-15 [Forum #53659](https://fabrikar.com/forums/index.php?threads/class-fabrik-helpers-juri-not-found.53659/) fix Class "Fabrik\Helpers\JURI" not found   
2023-02-14 [Forum #53654](https://fabrikar.com/forums/index.php?threads/captcha-plugin-show-when-logged-in.53645/) handle old ReCaptcha v1 as reCaptcha (checkbox) v2   
2023-01-29 Fix Rating element      
2023-01-17 [Forum #53604](https://fabrikar.com/forums/index.php?threads/mysqli-object-is-not-fully-initialized.53604/) Improved error message in case of failing Fabrik connection (instead of 'mysqli object is not fully initialized')   
2023-01-12 [Forum #53592](http://fabrikar.com/forums/index.php?threads/user-plugin-is-not-rendering-name-or-user-id.53592/) User elelemnt not rendering name or ID on new records, ID does not store  
2023-01-12 Fix calc element (Ajax-update if code contains \\)  
2023-01-12 Fix Enhanced Dropdown  
2023-01-09 [Issue #600](https://github.com/joomlahenk/fabrik/issues/600) Button element missing  
2023-01-08 [Issue #603](https://github.com/joomlahenk/fabrik/issues/603) 2 column PDF output broken; (edit) Fix incorrect end-of-group handling  
2023-01-05 [Issue #609](https://github.com/joomlahenk/fabrik/issues/609) List module "Show intro" setting   
2023-01-05 [Issue #606](https://github.com/joomlahenk/fabrik/issues/606) Remove hardcoded bootstrap list template and improve div template (BS5 styling, HTML ids)   
2023-01-05 [Issue #607](https://github.com/joomlahenk/fabrik/issues/607) Trim whitespace from group column widths; (edit)Don't count hidden fields in multi-col groups  
2022-12-24 [Issue #528](https://github.com/joomlahenk/fabrik/issues/528) Delete not working in row if list actions rendered as dropdown
  
**2022-12-20 Beta4b Release**  
2022-12-20 [Issue #598](https://github.com/joomlahenk/fabrik/issues/598) Error in sql update file for fabrik_cron    
2022-12-20 [Issue #599](https://github.com/joomlahenk/fabrik/issues/599) JSON string broken if "params" fields of the database tables fabrik_lists or fabrik_forms is too long  
2022-12-20 [Issue #598](https://github.com/joomlahenk/fabrik/issues/598) Class Factory not found  
2022-12-19 [Issue #586](https://github.com/joomlahenk/fabrik/issues/586) Can't delete row from list  

**2022-12-19 Beta4 Release**  
2022-12-18 [Issue #594](https://github.com/joomlahenk/fabrik/issues/594) Install fail: BLOB, TEXT, GEOMETRY or JSON column 'default' can't have a default value  
2022-12-16 [Issue #548](https://github.com/joomlahenk/fabrik/issues/548) Save part-edited records Form leads to error 0 on clear  
2022-12-14 [Issue #535](https://github.com/joomlahenk/fabrik/issues/535) Calc element not rendering HTML  
2022-12-14 [Issue #588](https://github.com/joomlahenk/fabrik/issues/588) List filter not working in Admin (also site)  
2022-12-14 [Issue #530](https://github.com/joomlahenk/fabrik/issues/530) Googlemap element works in list, not in form  
2022-12-14 [Issue #500](https://github.com/joomlahenk/fabrik/issues/500) Advanced search produces an error  
2022-12-12 [Issue #583](https://github.com/joomlahenk/fabrik/issues/583) Creating a list based on a view misses table name  
2022-12-11 [Issue #548](https://github.com/joomlahenk/fabrik/issues/548) Clearing a partially saved form leads to error 0  
2022-12-10 [Issue #576](https://github.com/joomlahenk/fabrik/issues/576) Finish publishing date cannot be cleared in forms and visualizations  
2022-12-10 [Issue #589](https://github.com/joomlahenk/fabrik/issues/589) Advanced search in admin needs BS5 styling    
2022-12-09 [Issue #577](https://github.com/joomlahenk/fabrik/issues/577) Unpublished list cannot be edited  
2022-12-09 [53564](https://fabrikar.com/forums/index.php?threads/birthday-element-error-php8.53564/) PHP8 Error in Birthday element  
2022-12-08 [Issue #585](https://github.com/joomlahenk/fabrik/issues/585) Saving an element shows empty green error message  

**2022-12-02 Beta3 Release**  
2022-11-30 [Issue #574](https://github.com/joomlahenk/fabrik/issues/574) Class 'BaseController' not found  
2022-11-30 [Issue #572](https://github.com/joomlahenk/fabrik/issues/572) Change fabrikar.com help links to https  
2022-11-29 [Issue #543](https://github.com/joomlahenk/fabrik/issues/543) [Issue #544](https://github.com/joomlahenk/fabrik/issues/544) List filter layout  
2022-11-29 [Issue #563](https://github.com/joomlahenk/fabrik/issues/563) Clear filter for search all   
2022-11-29 [Issue #537](https://github.com/joomlahenk/fabrik/issues/537) BS5 markup for radio button groups  
2022-11-28 [Issue #566](https://github.com/joomlahenk/fabrik/issues/566) Form Comment plugin call to member function getTableColumns on null  
2022-11-28 [Issue #569](https://github.com/joomlahenk/fabrik/issues/569) Error installing on J4 that did not have F! installed.  

**2022-22-27 Beta2c Release**  
2022-11-27 [Issue #565](https://github.com/joomlahenk/fabrik/issues/565) Remove old F3 update sql files so they do not run during install  
2022-11-27 [Issue #533](https://github.com/joomlahenk/fabrik/issues/533) Add email exists validation  
2022-11-27 [Issue #539](https://github.com/joomlahenk/fabrik/issues/539) Unable to import from CSV  

**2022-11-26 Beta2b Release**  
2022-11-26 [Issue #561](https://github.com/joomlahenk/fabrik/issues/561) Comments plugin shows database warning.  

**2022-11-26 Beta2a Release**  
2022-11-26 Multiple issues - SQL Update problems with Beta2.  
2022-11-26 [Issue #507](https://github.com/joomlahenk/fabrik/issues/507) Block user input on front end until Fabrik is loaded.  
2022-11-26 [Issue #560](https://github.com/joomlahenk/fabrik/issues/560) Upgrade F4-F4 should not delete the library.  
2022-11-26 [Issue #558](https://github.com/joomlahenk/fabrik/issues/558) Null date value. 
2022-11-24 [Issue #540](https://github.com/joomlahenk/fabrik/issues/540) Deprecated warning in Birthday element  

**2022-11-23 Beta2 Release**  
2022-11-23 [Issue #547](https://github.com/joomlahenk/fabrik/issues/546) & [Issue #546](https://github.com/joomlahenk/fabrik/issues/547) Updating to Beta1 causes sql errors  
2022-11-22 [Issue #549](https://github.com/joomlahenk/fabrik/issues/549) Plus sign wrong color in filters dialog  
2022-11-19 [Issue #543](https://github.com/joomlahenk/fabrik/issues/543) Up/Down arraows Missing  
2022-11-19 [Issue #540](https://github.com/joomlahenk/fabrik/issues/540) Deprecated errors in Birthday Element  
2022-11-17 [Issue #531](https://github.com/joomlahenk/fabrik/issues/531) Undefined method in Captcha plugin  
2022-11-13 [Issue #501](https://github.com/joomlahenk/fabrik/issues/501)    Advanced search strange layout after re-opening   (PR [#526](https://github.com/joomlahenk/fabrik/pull/526))   
2022-11-13 Typo in Googlemap viz (coords in viz missing), deprecated warning in Googlemaps element (PR [#525](https://github.com/joomlahenk/fabrik/pull/525))    
2022-11-12 [Issue #494](https://github.com/joomlahenk/fabrik/issues/494) and [Issue #519](https://github.com/joomlahenk/fabrik/issues/519]), Axjax validation icons, time element dropdown, time element php8 fix (PR [#520](https://github.com/joomlahenk/fabrik/pull/520) PR [#523](https://github.com/joomlahenk/fabrik/pull/523) )  
2022-11-11 [Issue #503](https://github.com/joomlahenk/fabrik/issues/503), List buttons alignment (PR [#517](https://github.com/joomlahenk/fabrik/pull/517) )  
2022-11-09 [Issue #347](https://github.com/joomlahenk/fabrik/issues/347), Access protection for "Reset Fabrik" (PR [#516](https://github.com/joomlahenk/fabrik/pull/516) )  
2022-11-07 [Issue #503](https://github.com/joomlahenk/fabrik/issues/503), Toggle list columns (PR [#504](https://github.com/joomlahenk/fabrik/pull/504), [#505](https://github.com/joomlahenk/fabrik/pull/505) )  
2022-11-07 [Issue #494](https://github.com/joomlahenk/fabrik/issues/494), Fail/success icon position in ajax validations, failed validation indication on group tabs in bootstrap_tabs (PR [#502](https://github.com/joomlahenk/fabrik/pull/502) )   
2022-11-06 [Issue #486](https://github.com/joomlahenk/fabrik/issues/486), Responsive CSS for List column visibility  
2022-11-06 [Issue #489](https://github.com/joomlahenk/fabrik/issues/489), fabrik hangs when saving element structure change.  
**2022-11-06 Beta1 release**