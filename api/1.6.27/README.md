# Application level API 1.6.27

## Installation instructions


1. unzip 1.6.27.7z to your plugin folder
2. put the following code line as first line in your application level python code and in your tests code

`import cast_upgrade_1_6_27 # @UnusedImport`

See full doc http://cast-projects.github.io/Extension-SDK/doc/application_level.html

## What's new

* Performance of broadcast (`cast.Extension.broadcast`): the event handlers of each plugin are indexed once instead of being searched at every broadcast, and plugins without a handler for the event are skipped; also applied by the upgrade pack to the plugins already loaded, at analysis and application level
* `save_property` for reference / referenceList properties (and properties typed by a category) on objects and links: `Object.save_property()`, `EnlightenLink.save_property()`, `CustomObject.save_property()` and links created by `create_link()`; values are objects, links (referenced by their id) or custom objects saved in the same pass
* `create_link()` documented as available in both passes, `end_application_create_objects` and `end_application`
* correction: `CustomObject.set_parent()` accepts a parent built by the API of the CAIP release as well as by the upgrade pack
