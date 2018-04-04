As a content editor or a developer there are a couple of details to be reminded of when managing the blog.

## Category Default Images
Sometimes a blog post might not have an image associated with it. In this case we show a default image based on the "B" words. Each "B" word maps to a Category. _Note: Currently blog posts can only have 1 category_

**Current Categories**
* Programming and Events - B Involved
* Collection and Materials - B Well-Read
* News - B - Connected

To add/remove or update categories you will need to update the "List" and "Landing" layouts for the blog content type.

## Category Icons
Category Icons are controlled by a Populator in Site Executive.

You can find it here: Modules/Applictions > Advanced Forms > Populator (tab) > BCPL_BLOG_Categories

The format of the list should be as follows:

```
Collection and Materials|fa-book
News|fa-bullhorn
Programming and Events|fa-calendar-check-o
```

The 'Delimiters' select option should be set to 'Vertical Bar (|)'

**Current Icons**
* Collection and Materials - `fa-book`
* News - `fa-bullhorn`
* Programming and Events - `fa-calendar-check-o`