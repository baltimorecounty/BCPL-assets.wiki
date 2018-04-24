The purpose of cache-busting is to force the end users to download the latest versions of static files, and has the side effect of letting us know what release corresponds to a deployed file.

## Cache busting the website

In order to cache-bust the website, the following files should have a version querystring appended and updated. 

For example, `myFile.js?v=1.1.0`.

### Homepage

Update the **BCPL-Home** template properties, and add/update the version querystrings for the following files:

/sebin/b/m/master.min.js
/sebin/d/o/homepage.min.js
/sebin/v/l/featured-events-widget.min.js


### Internal Site

### Single-Page Apps

## Cache busting Polaris