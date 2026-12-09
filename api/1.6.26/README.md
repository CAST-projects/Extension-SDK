# Application level API 1.6.26

## Installation instructions


1. unzip 1.6.26.7z to your plugin folder
2. put the following code line as first line in your application level python code and in your tests code

`import cast_upgrade_1_6_26 # @UnusedImport`

See full doc http://cast-projects.github.io/Extension-SDK/doc/application_level.html

## What's new

* CAST-MS analysis options: ManagmentBase.get_technology_options(), Application.get_options(), AnalysisUnit.get_options() (value, effective value and where it comes from), CASTAIP.set_options() / set_options_batch()
* DMT/CAST-MS automation: CASTAIP.clone_version(), reject_delivery(), drop_analysis_results(), generate_sets(), compute_function_points(), create_pl1_package(), get_activatable_discoverers(), activate_discoverer(), get_dmt_plugins(); force_extraction/force_discovery options of generate_version()
* CMS lock management: ManagmentBase.is_cms_lock_management_enabled(), set_cms_lock_management(), get_cms_lock_status()
* corrections: get_applications() hiding applications not yet synchronized, get_dmt_application() without DMT delivery, has_license_key_expired() with no license, logs of manage_extensions() in combined mode, creation of the CAST-MS connection profiles file
