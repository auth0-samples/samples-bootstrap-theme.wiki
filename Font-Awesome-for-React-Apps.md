```bash
npm i --save-dev @fortawesome/react-fontawesome
```

Add the following to your application entrypoint:
```js
import { library } from '@fortawesome/fontawesome-svg-core'
import { faLink } from '@fortawesome/free-solid-svg-icons'

library.add(faLink)
```

To use the icon inside a component:
```jsx
import React from 'react'
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome'

export const Link = () => <FontAwesomeIcon icon="link" />
```