## Standard SE Content
Unless noted below, all web pages are standard Site Executive content pages. Their **navigation** is defined by a dynamic content module at the folder level. **Breadcrumbs** are defined by folder structure.

## Non-Standard SE Content
**Branch detail** pages are template-based. Rather than containing editable content on the page, they share a template that assembles a series of content inclusions. The H1 of each page is pulled from its SE Page Title.

## Dynamic Content
### Pages/Apps
<table>
  <tr>
    <th>Page/Component</th>
    <th>Data Source</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>Blog</td>
    <td>SE Structured Content (JSON)</td>
    <td><ul><li>Structured content is consumed in JSON format via our BCPL web service.<li>Front-end UI is a React SPA.The React app is uploaded to SE as the blog layout and landing page views.<li>Individual blog posts are vanilla SE structured content.</ul></td>
  </tr>
  <tr>
    <td>Emergency Alerts</td>
    <td>SE Structured Content (Scraped HTML)</td>
    <td><ul><li>SE structured content populates a hidden page, which is scraped by the BCPL web service.<li>JavaScript posts active messages and changes alert color based on issue type.</ul> </td>
  </tr>
  <tr>
    <td>Events</td>
    <td>Evanced API</td>
    <td><ul><li>Event data is passed via the Demco SignUp API to the BCPL web service.<li>Front-end UI isan Angular SPA.</ul></td>
  </tr>
  <tr>
    <td>Locations</td>
    <td>JSON Data File</td>
    <td><ul><li>JSON file is uploaded to SE. (See attributes.) <li>Front end UI isan Angular SPA.</ul></td>
  </tr>
  <tr>
    <td>Research Databases</td>
    <td>SE Structured Content (Scraped HTML)</td>
    <td><ul><li>SE structured content populates a hidden page, which is scraped by the services server.<li>Front-end UI isan Angular SPA.</ul></td>
  </tr>
</table>

### Components/Widgets
<table>
  <tr>
    <th>Page/Component</th>
    <th>Data Source</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>Book Cover Feed</td>
    <td>Polaris ContentXChange (JSON)</td>
    <td><ul><li>JSON data is consumed by our BCPL web service.<li>Front end display is a carousel or grid format utilizing slick.js and handlebars.js.<li>Various display options and behavior of destination link anchor are configurable with custom attributes.</ul></td>
  </tr>
  <tr>
    <td>Events Feed</td>
    <td>Evanced API</td>
    <td><ul><li>Event data is passed via the Demco SignUp API to our services server.<li>Component front-end UI is Angular. Widget is embedded on SE page as content inclusion<li>Some details of events display is configurable with custom attributes.</ul></td>
  </tr>
  <tr>
    <td>Site Search</td>
    <td>Google Search Data</td>
    <td><ul><li>Search service is provided by Google CSE.<li>An embedded Google widget is styled to match the site.<li>Some limited control over search options is available in the CSE admin panel.<li>More specific control of the layout is configurable in the widget code.</ul></td>
  </tr>
</table>