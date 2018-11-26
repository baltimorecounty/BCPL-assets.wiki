## Adding a New Branch

1. The branch-amenities.json file will need to be updated in SE (for now) with the new branch locations. A libAnswerID must be added to the new location
    ex: "libAnswersId": 1234,
2. After the branch-amenities.json has been updated the constants.js file must be updated with the new Branch ID's
    ex: allBranchIds: [6319,6864,6865,6866,6867,6868,6869,6870,6871,6872,6873,6874,6875,6876,6877,6878, 1234],
file locations: 
    root\dist\data\branch-amenities.json
    root\js\constants.js

## Removing an existing branch

## General Contact Link
In order to add a general contact link, simply add a class of `branch-email` to anchor element.

```html
<a class="branch-email" href="#">Email a General Question or Request</a>
```