1. [Standard SE Content](#standard-se-content)
1. [Non-Standard SE Content](#non-standard-se-content)
1. [Dynamic Content](#dynamic-content)
   1. [Pages/Single-Page Apps](#pagessingle-page-apps)
   1. [Components/Widgets](#componentswidgets)
   1. [External Applications](#external-applications)


## Standard SE Content
Unless noted below, all web pages are standard Site Executive content pages.

- **Global Navigation** is a single content inclusion applied to every template.

- **Local navigation** is defined by a dynamic content module at the folder level.

- **Breadcrumbs** are defined by folder structure.

## Non-Standard SE Content
**Branch detail** pages are template-based. Rather than containing editable content on the page, they share a template that assembles a series of content inclusions. The H1 of each page is pulled from its SE Page Title.

## Dynamic Content
### Pages/Single-Page Apps
<table>
  <tr>
    <th>Page/Component</th>
    <th>Data Source</th>
    <th>Details</th>
  </tr>
  <tr>
    <td><a href="https://www.bcpl.info/blog">Blog</a></td>
    <td>SE Structured Content (JSON)</td>
    <td><ul><li>Structured content is consumed in JSON format via the <a href="https://services.bcpl.info">BCPL web service</a>.<li>Front-end UI is a React SPA.<li>The React app is uploaded to SE as the blog layout and landing page views.<li>Individual blog posts are vanilla SE structured content.</ul></td>
  </tr>
  <tr>
    <td><a href="https://www.bcpl.info/alerts.html">Emergency Alerts</td>
    <td>SE Structured Content (Scraped HTML)</td>
    <td><ul><li>SE structured content populates a <a href="https://www.bcpl.info/_structured-content/BCPL_Alerts">hidden page</a>, which is scraped by the <a href="https://services.bcpl.info">BCPL web service</a>.<li>JavaScript posts active messages and changes alert color based on issue type.</ul> </td>
  </tr>
  <tr>
    <td><a href="https://www.bcpl.info/events-and-programs/list.html">Events</a></td>
    <td>SignUp API</td>
    <td><ul><li>Event data is passed via the <a href="https://bcpl.evanced.info/api/swagger/ui/index#/SignupApi">Demco SignUp API</a> to the <a href="https://services.bcpl.info">BCPL web service</a>.<li>Front-end UI is an Angular SPA.</ul></td>
  </tr>
  <tr>
    <td><a href="https://www.bcpl.info/locations/index.html">Locations</a></td>
    <td>JSON Data File</td>
    <td><ul><li>JSON file is uploaded to SE. (See attributes.) <li>Front-end UI is an Angular SPA. <li>Map uses Google Maps API.</ul></td>
  </tr>
  <tr>
    <td><a href="https://www.bcpl.info/books-and-more/databases.html">Research Databases</a></td>
    <td>SE Structured Content (Scraped HTML)</td>
    <td><ul><li>SE structured content populates a <a href="https://www.bcpl.info/_structured-content/BCPL_Databases">hidden page</a>, which is scraped by the services server.<li>Front-end UI is an Angular SPA.</ul></td>
  </tr>
</table>

### Components/Widgets
<table>
  <tr>
    <th>Component</th>
    <th>Data Source</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>Book Cover Feed</td>
    <td>Polaris ContentXChange (JSON)<br /><a href="https://catalog.bcpl.lib.md.us/ContentXchange/APICarouselToolkit/1/57636/2?callback=callback"><em>Example</em></a></td>
    <td><ul><li>JSON data is consumed by our BCPL web service.<li>Front end display is a carousel or grid format utilizing slick.js.<li>Various display options and behavior of destination link anchor are configurable with <a href="https://github.com/baltimorecounty/BCPL-assets/wiki/Creating-a-Book-Carousel-or-Grid">custom attributes and JS settings</a>.</ul></td>
  </tr>
  <tr>
    <td>Events Feed</td>
    <td>Evanced API</td>
    <td><ul><li>Event data is passed via the Demco SignUp API to our services server.<li>Component front-end UI is Angular. Widget is embedded on SE page as content inclusion.<li>Some details of events display are configurable with <a href="https://github.com/baltimorecounty/BCPL-assets/wiki/Creating-a-Book-Carousel-or-Grid">custom attributes</a>.</ul></td>
  </tr>
  <tr>
    <td>Site Search</td>
    <td>Google Search Data</td>
    <td><ul><li>Search service is provided by Google CSE.<li>An embedded Google widget is styled to match the site.<li>Some limited control over search options is available in the CSE admin panel.<li>More specific control of the layout is configurable in the widget code and style from site CSS.</ul></td>
  </tr>
</table>

### External Applications
<table>
  <tr>
    <th>Application</th>
    <th>Data Source</th>
    <th>Details</th>
  </tr>
 <tr>
    <td><a href="https://jobs.bcpl.info/Careers/">Catalog (Polaris)</a></td>
    <td>External Tool</td>
    <td><ul><li>Polaris is an entirely separate application that controls a number of library functions -- the primary uses online include the public catalog and account management.<li>Polaris is heavily styled via custom CSS and direct edits to ASP pages.<li>Additional customization is accomplished via the Polaris Console (admin client) and the Polaris Language Editor.</ul></td>
  </tr>
  <tr>
    <td><a href="https://jobs.bcpl.info/Careers/">Jobs (CyberRecruiter)</a></td>
    <td>External Tool and SE Structured Content</td>
    <td><ul><li>Job application and account management are all handled in an external application, <a href="https://jobs.bcpl.info/Careers/">CyberRecruiter</a>, which is managed by BCPL HR.<li>Basic styling of the tool is provided by custom CSS written by Web Services.<li>Basic job details are included as SE structured content for display on the website before linking away to the app.</ul></td>
  </tr>
</table>