This guide will demonstrate how to integrate this theme into a web application. Some details may differ depending on the technical stack your web application uses, but the basics will be the same.

## Using the theme assets

To integrate the theme assets into a web application, simply copy the theme CSS and Javascript as resources to be served by your application:

* [auth0.min.css](https://github.com/auth0-quickstarts/samples-bootstrap-theme/blob/master/dist/css/auth0-theme.min.css)
* [auth0.min.js](https://github.com/auth0-quickstarts/samples-bootstrap-theme/blob/master/dist/js/auth0-theme.min.js)

> The plan is to make these assets available via the CDN. For now, copy them locally into your application.

The theme requires jQuery, which you can obtain from a CDN:

```html
<link rel="stylesheet" href="/css/auth0-theme.min.css" />
<script src="http://code.jquery.com/jquery.js"></script>
<script src="/js/auth0-theme.min.js"></script>
```

## Configuring icons

The theme makes use of certain icons, such as the link icon that appears on the home page. This guide will demonstrate how to add these icons using [Font Awesome](https://fontawesome.com/), although the same icons could be found on different icon packs.

To integrate Font Awesome, simply use the CSS from a CDN:

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.8.2/css/all.css" />
```

## HighlightJS

HighlightJS is used on some pages to show code/JSON snippets. HighlightJS must be bound to specific elements on the page.

To use HighlightJS, we need to include highlight.js and the monokai-sublime CSS theme. We also need to initialize HighlightJS:

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/9.15.8/styles/monokai-sublime.min.css"/>
<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/9.15.8/highlight.min.js"></script>

<script>hljs.initHighlightingOnLoad();</script>
```

To render code snippets, simply put the snippet inside a code element, and apply the class for the language for syntax highlighting:

```html
<pre class="rounded"><code class="json" id="profileJsonEl">{"foo": "bar"}</code></pre>
```

## Example

You can see a complete example of using this theme in a web application in the [spring-security-mvc-sample](https://github.com/auth0-samples/auth0-spring-security-mvc-sample)