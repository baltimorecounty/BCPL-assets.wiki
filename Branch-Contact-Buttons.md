## Overview

The [libanswers-locations-email-buttons.js](https://github.com/baltimorecounty/BCPL-assets/blob/integration/js/libanswers-locations-email-buttons.js) script will look through the [branch-amenities.json](https://github.com/baltimorecounty/BCPL-assets/blob/integration/dist/data/branch-amenities.json) file that has all the branches and creates a place holder for each entry. Inside of each entry are a list of options that can be displayed if they are added. A brief description has been supplied for each option below.

    **Example**:
          
## Adding a New Branch

1. The [branch-amenities.json](https://github.com/baltimorecounty/BCPL-assets/blob/integration/dist/data/branch-amenities.json) file will need to be updated in SE (for now) with the new branch locations. A libAnswerID must be added to the new location: 

    **Example**:
    ```javascript
    {
      "id": 1,
      "name": "New Branch",
      "libAnswersId": 1234,
      ...
    ```
1. After the branch-amenities.json has been updated the [constants.js](https://github.com/baltimorecounty/BCPL-assets/blob/integration/js/constants.js) file must be updated with the new Branch ID's. You will also need to recompile the constants.js file:

    **Example**:
    ```javascript
      /* 1234 is your new libanswers id */
      allBranchIds: [ 6875, 6876, 6877, 6878, 1234 ]
    ```

## Removing an existing branch

In order to remove a branch you will need to follow the steps to create a branch, but instead of adding, you will remove the existing data in the [branch-amenities.json](https://github.com/baltimorecounty/BCPL-assets/blob/integration/dist/data/branch-amenities.json) and [constants.js](https://github.com/baltimorecounty/BCPL-assets/blob/integration/js/constants.js) files.

## Markup

You may want to include a link on the page follow the sections below to include a contact button on your page.

### General Contact Link
In order to add a general contact link, simply add a class of `branch-email` to anchor element.

```html
<a class="branch-email" href="#">Email a General Question or Request</a>
```