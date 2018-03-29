On some pages you want create additional links in the secondary nav. This guide will describe how to do so.

## Create the Inclusion
1. Login to Site Executive
1. Navigate to the bcpl site
1. _inclusions < related-topics
1. Create a structure that matches the target page that you want to include these related topics, making it easy to follow
1. Create a page and name it the same as the target page you are including the inclusion in. Use the default template for this inclusion.

## Edit the Related Topics
There are two methods for creating a related topics inclusion. With either method **you should use the Site Executive tools to add and remove list items and/or links as well as editing links**.

### Copy Existing
You can either make a copy of another existing related topics inclusion and edit it. For this method you will need to:
1. Edit the links to match your needs
1. Publish 

### Creating from Scratch
You will need the following markup to create related topics

```html
<div class="related-topics-widget hidden">
  <h3>Related Topics</h3>
  <ul>
    <li>&nbsp;</li>
    <li>&nbsp;</li>
    <li>&nbsp;</li>
  </ul>
</div>
```
After you have included this markup:
1. Replace the `&nbsp;` with a link using the Site Executive tools
1. Publish the page

## Adding Related Topics to Your Page
Once your Related Topic inclusion has been created, you can include it on your page:
1. Navigate to the target page
1. Edit the page
1. Create an inclusion at the very bottom of the page and point it to the appropriate related topics inclusion (the one you just created likely)
1. Save
1. Republish the Page

_Note_: It doesn't really matter where you put this inclusion on the page, as it will be hidden initially, and moved around on the page before it's visible. It's desired position is at the end of the page so that it doesn't distract the editor from regular content updates.