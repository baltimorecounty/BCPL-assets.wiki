## Examples
* Databases
* Locations

## Initialize the Filter Page
In order to initialize the filter page you must pass in the type of filter on the app code.

```html
<div 
  class="col-xs-12" 
  ng-app="filterPageApp"
  ng-controller="FilterPageCtrl as filterPage"
  ng-init="filterPage.setFilterType('locations')"
  ng-cloak>
```