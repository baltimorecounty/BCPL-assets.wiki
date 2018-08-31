## List View

www.bcpl.info/blog

1. On initial load, page skeleton should briefly render in the content area, then cards should fade in.
1. Cards should include post title, thumbnail, short description, publish date and category.
1. Any card that doesn't have a thumbnail defined should show a "B word" icon as a placeholder.
1. Cards should be sorted by date, with newest on top.

### Load More/Pagination

1. When clicked, **Load More** button should become inactive, and a spinner should render.
1. 10 more cards should fade in at the bottom of the list.

Repeat steps **1 and 2** above to verify multiple sets of cards can be loaded.

### Counter

1. On initial load, the counter displays the number of visible posts and the total number of active posts, e.g., "Showing 10 of 71 posts."
1. Selecting the **Load More** button increases the count in increments of 10, e.g., "Showing 20 of 71 posts."
1. Changing filters resets the count to 10 and displays the total number of posts in the selected category, e.g., "Showing 10 of 25."

### Filtering

1. On initial load, the **Categories** filter group should default open with **Show All** selected.
1. Choose a filter category.
1. A skeleton should appear briefly while loading, then 10 matching cards should fade in.
1. Cards should be sorted by date, newest first.
1. **Load More** should behave as described above, and only cards that match the selected filter should be loaded and shown.
1. Changing a filter should reduce the number of cards to 10, regardless of how many had been previously loaded.

### Global
1. Verify toggling "Adjust Contrast" changes colors but does not affect layout.

## Blog Post Detail

1. On the list screen, select any blog post.
1. A new page should render.
1. Verify the post matches the link you clicked on to get to the post.
1. Verify the date and author are listed.
1. At the bottom, verify the Category matches the corresponding icon on the main blog page.

### Breadcrumbs
1. Verify breadcrumbs collapse into an ellipsis.
1. Verify clicking on the ellipsis allows you to select hidden links.

### Left Nav
1. Verify you can return to the previous page.