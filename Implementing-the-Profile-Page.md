![Profile screen preview](https://github.com/auth0-samples/samples-bootstrap-theme/blob/master/docs/images/profile.png)

The aim of this screen is to give a simple but pleasing preview of the profile data that has been retrieved from the ID Token.

The implementation mostly makes use of built-in Bootstrap styles for margins and layout, although note the inclusion of the `profile-header` class on the containing div:

```html
<div class="container">
  <div class="row align-items-center profile-header">
    <div class="col-md-2">
      <img :src="profile.picture" class="rounded-circle img-fluid profile-picture">
    </div>
    <div class="col-md">
      <h2>{{ profile.name }}</h2>
      <p class="lead text-muted">{{ profile.email }}</p>
    </div>
  </div>

  <div class="row">
    <pre v-highlightjs class="rounded"><code class="json">{{ JSON.stringify(profile, null, 2) }}</code></pre>
  </div>
</div>
```

The `profile` symbol should be an object that contains the profile data from the ID Token.