The Contraster tool adds and removes a high-contrast style sheet from the page. The setting will remain in place until the browser tab is closed.

## Instructions

1. Place the following snippet on the page in order to activate the Contraster.

```HTML
<script>
$(document).ready(function() {
    bcpl.contraster.init({
        stylesheetUrl: '/sebin/x/v/master-high-contrast.min.css',
        contrastButtonSelector: '#contrastButton, .contraster .toggle-text',
        stylesheetMasterSelector: '#stylesheetMaster',
        stylesheetMasterHighContrastSelector: '#stylesheetMasterHighContrast'
    });
});
</script>
```

## Settings

* **stylesheetUrl** - Relative path to the stylesheet being toggled.
* **contrastButtonSelector** - jQuery-style selector for elements that trigger the Contraster. Multiple items should be comma-separated.
* **stylesheetMasterSelector** - jQuery-style selector for the main stylesheet. This tells the Contraster that the high-contrast style sheet must be on the page _after_ this stylesheet.
* **stylesheetMasterHighContrastSelector** - jQuery-style selector for the high-contrast stylesheet. 