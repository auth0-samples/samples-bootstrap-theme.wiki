![Profile screen preview](https://github.com/auth0-samples/samples-bootstrap-theme/blob/master/docs/images/profile.png)

The aim of this screen is to give a simple but pleasing preview of the profile data that has been retrieved from the ID Token.

The implementation mostly makes use of built-in Bootstrap styles for margins and layout, although note the inclusion of the `profile-header` class on the containing div:

```html
<div class="container">
  <div class="row align-items-center profile-header">
    <div class="col-md-2">
      <img src="<IMG URL HERE>" class="rounded-circle img-fluid profile-picture mb-3 mb-md-0">
    </div>
    <div class="col-md">
      <h2><!-- user profile name here --></h2>
      <p class="lead text-muted"><!-- user's email address here --></p>
    </div>
  </div>

  <div class="row">
    <pre class="rounded"><code class="json"><!-- JSON.stringify(profile, null, 2) --></code></pre>
  </div>
</div>
```

In the sample above, the user's profile image, name, and email address should be inserted into the correct points as instructed by the templating library in use. For JavaScript applications, `JSON.stringify` is enough to write out the token claims into a `code` block styled by Highlight.js.