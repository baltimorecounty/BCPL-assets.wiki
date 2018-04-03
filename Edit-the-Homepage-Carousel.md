## Slide HTML and Setting Backgrounds

The instructions below will assist you in creating slides and setting slide backgrounds.

### Backgrounds

You'll notice on the first line that the background image is set in the style attribute, and has a querystring for versioning. 

### Adding Slides

You may add as many slides as you wish by placing the slide HTML (below) inside the `<div class="hero-wrapper">` tag.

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