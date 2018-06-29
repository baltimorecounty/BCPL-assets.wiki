The instructions below will assist you in creating slides and setting slide backgrounds.

## Images

* Images should be uploaded to SE at 1400 by 500 pixels.
* Upload images with unique names to avoid issues with browser caching. See "Adding Slides" below for more information.

## Adding Slides

* The carousel may have a maximum of 5 slides.
* Add multiple slides by placing the slide HTML (below) inside the `<div class="hero-wrapper">` tag.
* The background image is set in the style attribute. Due to browser caching, make sure to change the name of image or add a query string for versioning. If you simply replace the image and keep the path the same, the new image will not show until the user's cache is cleared. 

### Sample Markup

```HTML
<div class="hero-background" style="background-image: url('/sebin/d/k/hero-image-4.jpg?v=1');">
  <div class="hero-foreground">
    <div class="container hero-callout-container">
      <div class="row">
        <div class="col-md-6 col-lg-4">
          <div class="callout">
            <h2 class="branding">Digital Library</h2>
            <p>Explore our array of downloadable material including ebooks, emagazines, audiobooks and streaming movies. Free with your library card.</p>
            <a data-linktype="EXTERNAL" data-newwindow="No" data-showtoolbar="No" externallink="SE generated link goes here" href="link goes here">Learn More</a>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>
```