The MyLibrarian Appoinment "email switcher" will:

1. Look at the branch name
1. Find that branch in branch-amenities.json
1. Read the email address from the `myLibrarianEmail` property
1. Populate the hidden `_seResultMail` field's value

Example: 

```JavaScript
{
        "id": 1,
        "name": "Arbutus",
        "libAnswersId": 6319,
        "address": "855 Sulphur Spring Road",
        "city": "Arbutus",
        "zip": "21227",
        "phone": "410-887-1451",
        "url": "/branches/arbutus/index.html",
        "email": "arbutus@bcpl.net",
        "myLibrarianEmail": "arsched@bcpl.net", // Property added here!
        "photo": "branch-arbutus.jpg",
        "location": {
            "lat": "39.24164898",
            "lng": "-76.71043047"
        },
        "attributes": [
            "Filter|Drive-Up Window|Many",
            "Filter|Fax Machines|Many",
            "Filter|Gaming|Many",
            "Filter|Local History Collection|Many",
            "Filter|Meeting Rooms|Many",
            "Filter|Passport Services|Many",
            "Filter|Quiet Areas|Many",
            "Filter|Study Rooms|Many"
        ]
    }
```