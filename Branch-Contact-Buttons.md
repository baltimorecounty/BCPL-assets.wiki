## Overview

BCPL utilizes a product called Libanswers to provide contact forms for each branch. 

Each branch has a Libanswers widget ID which can be provided by the Web Services team. 

In order to utilize this functionality we have a module located in our master JavaScript file loaded on each page of the site. This module is responsible for loading a Libanswers JavaScript file that corresponds to a branch and provides contact form functionality. Once this script is loaded on the page, you can add markup that will trigger a modal window which contains the contact form.

## Default Behavior

In order to add a general contact link, simply add a class of `branch-email` to an anchor element.

```html
<a class="branch-email" href="#">Email a General Question or Request</a>
```

In order to initialize the default behavior of the module, you can call the module:

```javascript
$(document).ready(function() {
  bcpl.libAnswers.init();
});
```
Note: This is already done in the master.js file, which allows you to add the markup without the initialization.

## Custom Behavior

In order to provide additional contact forms, outside of the general contact form, you must specify the branch ID's you wish to include and initialize the module. In most cases you can just use the constants for all branch ids `bcpl.constants.libAnswers.allBranchIds`. Your code would look something like:

```javascript
$(document).ready(function() {
  bcpl.libAnswers.init({
    ids: bcpl.constants.libAnswers.allBranchIds
  });
});
```

Your corresponding markup would be:

```html
<div class="branch-location-email-button s-la-widget" style="display: none;" id="s-la-widget-6319">
  <button id="s-la-widget-activator-6319" class="btn btn-default s-la-widget-activator" type="button">Email the Arbutus Branch</button>
</div>
```

In this case `6319` is the ID of the branch you wish to show the contact form. This markup is the default markup provided by Libanswers.

## Adding a New Branch

1. The [branch-amenities.json](https://github.com/baltimorecounty/BCPL-assets/blob/integration/dist/data/branch-amenities.json) file will need to be updated in SE (for now) with the new branch locations. A libAnswerdId must be added to the new location: 

    **Example**:
    ```javascript
    {
      "id": 1,
      "name": "New Branch",
      "libAnswersId": 1234,
      ...
    ```
1. After branch-amenities.json has been updated the [constants.js](https://github.com/baltimorecounty/BCPL-assets/blob/integration/js/constants.js) file must be updated with the new branch ID's. You will also need to recompile the constants.js file:

    **Example**:
    ```javascript
      /* 1234 is your new libanswers id */
      allBranchIds: [ 6875, 6876, 6877, 6878, 1234 ]
    ```

## Removing an existing branch

In order to remove a branch you will need to follow the steps to create a branch, but instead of adding, you will remove the existing data in the [branch-amenities.json](https://github.com/baltimorecounty/BCPL-assets/blob/integration/dist/data/branch-amenities.json) and [constants.js](https://github.com/baltimorecounty/BCPL-assets/blob/integration/js/constants.js) files.