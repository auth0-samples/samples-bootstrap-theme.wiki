The samples use [`ngx-highlightjs`](https://github.com/murhafsousli/ngx-highlightjs) for syntax highlighting.

## Installation

```bash
npm install -S ngx-highlightjs highlight.js
```

Import the module and the desired languages into the `app.module.ts` file (the samples currently only use the JSON module):

```ts
import { HighlightModule } from 'ngx-highlightjs';
import json from 'highlight.js/lib/languages/json';
```

Declare a function that defines which languages are in use:

```ts
export function hljsLanguages() {
  return [{ name: 'json', func: json }];
}
```

Import the HighlightJS module into the app:

```ts
@NgModule({
  declarations: [ // .. ],
  imports: [
    // ..
    HighlightModule.forRoot({
      languages: hljsLanguages
    })
  ],
  providers: [],
  bootstrap: [AppComponent]
})
```

### Import the theme stylesheet

The theme for the highlighter should be imported into your Angular app using the `angular.json` file:

```json
  "styles": [
    "node_modules/samples-bootstrap-theme/dist/css/auth0-theme.css",
    "src/styles.css",
    "node_modules/highlight.js/styles/monokai-sublime.css"
],
```

The samples use Monokai but [there are others](http://jmblog.github.io/color-themes-for-highlightjs).

## Usage

To create a code block with syntax highlighting, use the `highlight` directive:

```html
<code class="js rounded" [highlight]="responseJson"></code>
```

where `responseJson` is the JSON string that you want to highlight (or a string representation of whatever language you want to highlight).