Most SiteExecutive forms should open in a modal window triggered by a CTA button. To simplify this process, the forms and other necessary code are wrapped in a content inclusion.

* To add an existing form to a page, simply add its inclusion, located in **_inclusions > forms**.
* To create a new form, you can copy and modify an existing inclusion.

Use this guide to create a new form from scratch or understand how to modify an existing one.

## Add the Button to Trigger the Modal
You will need to add an `html snippet` to your page, here is an example of how it should look:

```html
<button type="button" class="btn btn-primary" data-toggle="modal" data-target="#my-meaningful-form-id">
  Schedule Now
</button>
```
Be aware of the following:
* **data-target** attribute - should describe your form and should be unique in the case that you have multiple forms on your page.
* **Button Text** - The text of the button should be your call to action text
* **Button Placement** - place the button where you want it to appear on the page, it does not matter where the form is in relation to the button

## Wrap the Form in the Required Modal Markup
This is where it gets a little tricky, you will need to modify the source of the page to get this to work. Without including your markup this is what your markup should look like for the modal:

```html
<div aria-hidden="true" aria-labelledby="schedule-my-librarian-form" class="modal fade" id="my-meaningful-form-id" role="dialog">
    <div class="modal-dialog" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <!-- insert an object inclusion here you will want, inclusions/shared/modal-close-button -->
                <h4 class="modal-title">A Title that Describes Your Form Goes Here</h4>
            </div>
            <div class="modal-body">
                <!-- the site executive form goes here -->
            </div>
        </div>
    </div>
</div>
```
**Be aware**, you will need to make sure your the id of the parent container matches the data-target in the button you created in the first step. In the examples above the data-target="#my-meaningful-form-id" and the id of the container is "my-meaningful-form-id".

## Test
Once you save your page, confirm the following:
1. The form is not visible
1. Your call to action button is visible
1. When you select your call to action button, your modal appears

If everything works you are a rockstar!