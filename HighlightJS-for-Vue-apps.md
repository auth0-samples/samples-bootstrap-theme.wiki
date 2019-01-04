The Vue implementation works by creating a [custom directive](https://vuejs.org/v2/guide/custom-directive.html), which is used to apply HighlightJS to the element that the directive is applied to.

First, install the library:

```bash
npm install --save-dev highlight.js
```

Create a new file in `src/directives/highlight.js` with the following content:

```js
import hljs from "highlight.js/lib/highlight";
import json from "highlight.js/lib/languages/json";
import "highlight.js/styles/monokai-sublime.css";

hljs.registerLanguage("json", json);

export default {
  deep: true,
  bind: function(el, binding) {
    // on first bind, highlight all targets
    let targets = el.querySelectorAll("code");
    targets.forEach(target => {
      // if a value is directly assigned to the directive, use this
      // instead of the element content.
      if (binding.value) {
        target.textContent = binding.value;
      }
      hljs.highlightBlock(target);
    });
  },
  componentUpdated: function(el, binding) {
    // after an update, re-fill the content and then highlight
    let targets = el.querySelectorAll("code");
    targets.forEach(target => {
      if (binding.value) {
        target.textContent = binding.value;
        hljs.highlightBlock(target);
      }
    });
  }
};
```

> **Note**: This sample only imports the JSON language. For other languages, modify the import to bring in the languages you want, and make sure they are registered using `hljs.registerLanguage`

Register the directive at the entrypoint of your Vue app:

```js
import HighlightJs from "./directives/highlight";

// ...

Vue.directive("highlightjs", HighlightJs);
```

Find an element that you want to apply HighlightJS to:

```html
<pre v-highlightjs class="rounded">
  <code class="json">
  {
    "some json code": true
  }
  </code>
</pre>
```