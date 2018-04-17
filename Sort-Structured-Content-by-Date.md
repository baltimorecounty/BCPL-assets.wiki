These steps will help you to sort structured content by a custom date, in descending order.

## Instructions

1. Go into Modules/Applications > BCPL Blog > Fields > Edit "Content Date" and change the context to "required”.
1. Download a copy of the Landing Page Layout from Modules/Applications > BCPL Blog Content Type
1. Apply the change to layout in your favorite text editor - Line 29 change content.get_startDate().value to content.get_printDate().value.
1. Upload the updated file to the Content Type Layout for Landing and List
1. Navigate to the Blog within the site and restore the layouts for landing and list