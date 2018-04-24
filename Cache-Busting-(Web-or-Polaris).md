The purpose of cache-busting is to force the end users to download the latest versions of static files, and has the side effect of letting us know what release corresponds to a deployed file.

## Cache busting the website

In order to cache-bust the website, the following files should have a version querystring appended and updated. 

For example, `myFile.js?v=1.1.0`.

### Homepage

Update the **BCPL-Home** template properties, and add/update the version querystrings for the following files:

* /sebin/b/m/master.min.js
* /sebin/d/o/homepage.min.js
* /sebin/v/l/featured-events-widget.min.js
* /sebin/h/f/master.min.css
* /sebin/r/e/home.min.css
* /sebin/z/p/master-print.min.css
* /sebin/l/w/ie.min.css

### Internal Site

Update properties of the following templates:

* BCPL-Blog
* BCPL-Internal-Full-Width
* BCPL-Internal-Hub
* BCPL-Internal-Secondary-Nav
* BCPL-Internal-Secondary-Nav-Branches

to version the following files:

* /sebin/h/f/master.min.css
* /sebin/z/p/master-print.min.css
* /sebin/l/w/ie.min.css
* /sebin/b/m/master.min.js

### Single-Page Apps
You'll want to go to the specific pages and update the properties to cache-bust the Angular Single-Page Apps.

#### Databases (same file as Locations)
* /sebin/x/c/app.js

#### Locations (same file as Databases)
* /sebin/x/c/app.js

#### Events
* /sebin/x/d/app.js

## Cache busting Polaris