The page layout includes three main elements:

* The navigation bar
* The main content area
* The footer

![Page layout](https://github.com/auth0-samples/samples-bootstrap-theme/blob/master/docs/images/preview-home-layout.png)

The general markup of the page should look something like the following, notwithstanding individual framework requirements:

```html
<!DOCTYPE html>
<html lang="en" class="h-100">
  <head>
    <meta charset="utf-8" />
    <title>Sample Project</title>
    <base href="/" />

    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <link rel="icon" type="image/x-icon" href="favicon.ico" />
  </head>
    <body class="h-100">
      <div class="d-flex flex-column h-100">
        <!-- navigation component here -->

        <div class="flex-grow-1 flex-shrink-1">
          <!-- main content or router output here -->
        </div>

        <!-- footer component here -->
      </div>
  </body>
</html>

```

## Notes

There are a few specific CSS requirements for this layout to work correctly, mainly to allow the footer to rest at the bottom of the page even when there is not enough page content:

* The `html` and `body` tags have the `h-100` class, giving them 100% height
* The application wrapper `div` inside `body` uses [Bootstrap's Flexbox classes](https://getbootstrap.com/docs/4.0/utilities/flex/) to ensure that the nav, content and footer display in column format
* The main content area uses Flex to make sure it takes up all its available area, pushing the footer to the bottom

Your framework-specific components and router outlet can be used here where marked.