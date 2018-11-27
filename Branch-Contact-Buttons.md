## Overview

The [libanswers-locations-email-buttons.js](https://github.com/baltimorecounty/BCPL-assets/blob/integration/js/libanswers-locations-email-buttons.js) script will look through the [branch-amenities.json](https://github.com/baltimorecounty/BCPL-assets/blob/integration/dist/data/branch-amenities.json) file that has all the branches and creates a button for each entry that opens a contact form, as long as the LibAnswerId has been added to the constants file. Inside of each entry in the json file are a list of options that can be displayed if they are added. A brief description has been supplied for each option below.

**Example**:
```javascript
{
        "id": 1, -- 'Branch ID'
        "name": "Arbutus", -- 'Name of the location'
        "libAnswersId": 6319, -- 'Used to connect javascript to the record'
        "address": "855 Sulphur Spring Road", -- 'Address'
        "city": "Arbutus", -- 'City'
        "zip": "21227", -- 'Zip'
        "phone": "410-887-1451", -- 'Phone'
        "url": "/branches/arbutus/index.html", -- 'Website for the branch'
        "email": "arbutus@bcpl.net", -- 'Generic email'
        "myLibrarianEmail": "arsched@bcpl.net", -- 'Email directly to librarian'
        "photo": "branch-arbutus.jpg", -- 'Photo for the branch' 
        "location": { -- 'GIS location for the map'
            "lat": "39.24164898",
            "lng": "-76.71043047"
        },
        "attributes": [ -- 'Amenities that this particular branch offers' 
            "Filter|Drive-Up Window|Many",
            "Filter|Fax Machines|Many",
            "Filter|Gaming|Many",
            "Filter|Local History Collection|Many",
            "Filter|Meeting Rooms|Many",
            "Filter|Passport Services|Many",
            "Filter|Quiet Areas|Many",
            "Filter|Study Rooms|Many"
        ]      
```
          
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