## Installation

```bash
npm install --save-dev @fortawesome/angular-fontawesome
```

In your `app.module.ts` file, import the module:

```ts
import { FontAwesomeModule } from "@fortawesome/angular-fontawesome";
```

Then add the module to the application imports:

```ts
@NgModule({
  declarations: [...],
  imports: [
    // ..
    FontAwesomeModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
```

## Usage Example

Inside a component that uses an icon:

1. Import the icon: `import { faLink } from '@fortawesome/free-solid-svg-icons';`
2. Declare a class-level property with the icon as the value: `faLink = faLink`

```ts
import { Component, OnInit } from '@angular/core';
import { faLink } from '@fortawesome/free-solid-svg-icons';

@Component({
  selector: 'app-home-content',
  templateUrl: './home-content.component.html',
  styleUrls: ['./home-content.component.css']
})
export class HomeContentComponent {
  faLink = faLink;
}
```

Finally, explicitly reference the icon in the component HTML file:

```html
<fa-icon [icon]="faLink"></fa-icon>
```
