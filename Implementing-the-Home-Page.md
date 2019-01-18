![Theme preview](https://github.com/auth0-samples/samples-bootstrap-theme/blob/master/docs/images/app-homepage.png)

The homepage is mostly made up of standard Bootstrap markup with a couple of custom classes that are styled by the theme library. The content is primarily a logo, headings and some informational text that embed [Font Awesome icons](https://github.com/auth0-samples/samples-bootstrap-theme/wiki/Setting-Up-Dependencies#installing-and-configuring-icons).

## Logo

The logo is a static image, which should be placed into your public folder and simply referenced in the HTML.

## The Main Content Area

The layout for the content area after the horizontal break is mostly made up from Bootstrap's built-in grid styles.

The columns holding the content are 5 units wide each, with a responsive `md-*` gutter in the middle. As such, the markup looks like this:

```html
<div class="next-steps">
    <h2 class="mt-5 text-center">What can I do next?</h2>
    <div class="row">
        <div class="col-md-5">
          <h6 class="mb-3">
            <!-- heading -->
          </h6>
          <p><!-- body --></p>
        </div>

        <div class="col-md"></div>

        <div class="col-md-5">
          <h6 class="mb-3">
            <!-- heading -->
          </h6>
          <p><!-- body --></p>
        </div>
    </div>

    <!-- second row -->
    <div class="row">
        <div class="col-md-5">
          <h6 class="mb-3">
            <!-- heading -->
          </h6>
          <p><!-- body --></p>
        </div>

        <div class="col-md"></div>

        <div class="col-md-5">
          <h6 class="mb-3">
            <!-- heading -->
          </h6>
          <p><!-- body --></p>
        </div>
    </div>
</div>
```

Notice that the whole section is wrapped in a `div` element with a class of `next-steps`. This is used to give the rows and columns and some extra margin and padding.

In this example, a "link" icon is used from Font Awesome inline with the headings.