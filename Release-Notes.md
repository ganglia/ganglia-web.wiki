# Release notes

## Version 3.7.0 - Released 2015-05-21

   * Cubism integration [[https://github.com/ganglia/ganglia-web/wiki/Cubism-integration]]
   * Ganglia Reporting [[https://github.com/ganglia/ganglia-web/wiki/Ganglia-Reports]]
   * Couple reported XSS issues have been corrected

## Version 3.6.2 - Released 2014-08-03

   * Performance improvements including https://github.com/ganglia/ganglia-web/pull/240, https://github.com/ganglia/ganglia-web/commit/6df16c88131a828ce6b9855eca7fbfcc5146a2ae
   * New clearer heatmaps https://github.com/ganglia/ganglia-web/pull/235
   * Other minor improvements and fixes

## Version 3.5.7 - Released 2013-02-18

   * Required Jquery files were missing from 3.5.6 release. Included in this one

## Version 3.5.6 - Released 2013-02-14

   * Number of fixes to address XSS (Cross Site Scripting) issues
   * Enhancement to the host view if use option "metric_groups_initially_collapsed". Clicking on metric groups dynamically loads images instead of reloading the page
   * Fixed mobile view
   * Incorporate legend in the selection when doing Inspect graph
   * Stacked graph fixes
   * Numerous other fixes and enhancements

## Version 3.5.2 - Released 2012-07-16

   * Fix for stacked graphs not showing after upgrading to 3.5.1
   * Inspect graph now uses AJAX calls to retrieve data which should help in situations where users use Basic authentication

## Version 3.5.1 - Released 2012-07-13

   * Security advisory
   * Support for same hostname being in multiple clusters

## Version 3.5.0 - Released 2012-06-18

   * Enable zoom to a selection in Inspect Graph
   * Add Jump to Metric group drop down [[https://github.com/ganglia/ganglia-web/pull/99]]
   * Add Timeshift functionality to graphs
   * Other misc fixes and improvements

## Version 3.4.2 - Released 2012-05-08

   * Improvements to the live dashboard
   * Fixed the aggregate graphs metric auto complete which broke in 3.4.1
   * Add ability to specify critical and warning thresholds. Use in Live Dashboard and Views.
   * Minor bug fixes

## Version 3.4.1 - Released 2012-05-02

   * Major improvements to Inspect Graph thanks to Peter Piela - deselect all data sources, select individual sources, change graph type from stack to line and vice versa
   * Live Dashboard - integration of Tasseo [[https://github.com/obfuscurity/tasseo]] with Ganglia. You can view a demo [[http://fjrkr5ab.joyent.us/ganglia-2.0/tasseo.php?view_name=load]]
   * Metrics drop down now includes ability to select optional reports