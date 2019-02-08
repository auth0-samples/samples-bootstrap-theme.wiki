![](https://github.com/auth0-samples/samples-bootstrap-theme/blob/master/docs/images/external-api.png)

The demo app includes the ability to call an external API. The response from the API is simply written out to the page inside a code block enhanced using [HighlightJS](https://highlightjs.org/).

The main bulk of this page uses standard Bootstrap markup except for the API response block, which requires a couple of classes to be added.

This is the key markup:

```html
<div class="result-block-container">
  <div class="result-block">
    <h6 class="muted">Result</h6>
    <pre>
      <code class="js rounded">JSON.stringify(apiMessage, null, 2)</code>
    </pre>
  </div>
</div>
```

> Here, `apiMessage` is a Vue data property that stores the response from the server. This should be translated to whatever framework is being implemented.

By default, this will be hidden until the `<div class="result-block">` element also has the `show` class. e.g. `<div class="result-block show">`. This is to facilitate the nice animation that executes when the response comes back from the API call. If this effect is desired, then you should dynamically add the class to the element once the API call has returned with the data. Otherwise, you should statically add the `show` class and hide the whole `response-block-container` element until the response has returned.

The effect can be seen in this short animation:

![](https://github.com/auth0-samples/samples-bootstrap-theme/blob/master/docs/images/external-api-anim.gif)