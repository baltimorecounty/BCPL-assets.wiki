In some cases you may want to create a form that is embedded in a modal. By following this guide you will be well on your way to doing that.

## Add the Button to Trigger the Modal
You will need to add an `html snippet` to your page, here is an example of how it should look:

```html
<button type="button" class="btn btn-primary" data-toggle="modal" data-target="#schedule-my-librarian-form">
  Schedule Now
</button>
```
Be aware of the following:
* data-target - should describe your form and should be unique in the case that you have multiple forms on your page.
* Button Text - The text of the button should be your call to action text
* Button Placement - place the button where you want it to appear on the page, it does not matter where the form is in relation to the button