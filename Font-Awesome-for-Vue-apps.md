# Using Font Awesome in Vue apps

```bash
npm install --save-dev @fortawesome/vue-fontawesome
```

Add the following to your application entrypoint:

```js

import { FontAwesomeIcon } from "@fortawesome/vue-fontawesome";

library.add(faUser, faLink);

Vue.component("font-awesome-icon", FontAwesomeIcon);
```

To use the icon inside a template:

```html
<font-awesome-icon icon="link"/>
```