This document is designed to serve as a guide for implementing the custom quickstarts design. While the design itself simply extends [Bootstrap 4](https://getbootstrap.com/docs/4.0/getting-started/introduction/), some additional classes and minor styles are required inside the application in order to achieve the desired look and feel, which cannot be easily assimilated into this theme library.

The ultimate goal would be to push as much of the design implementation as possible into this library. As such, as suggestions for doing so would be welcome.

![Theme preview](https://github.com/auth0-samples/samples-bootstrap-theme/blob/master/docs/images/preview-home.png)

## Prerequisites

This guide assumes that the project uses some kind of build tool or CLI, such as [Webpack](https://webpack.js.org/) or [`create-react-app`](https://reactjs.org/docs/create-a-new-react-app.html#create-react-app) (which uses Webpack).

## Using the Theme Assets

To integrate the theme assets into a project, first import the CSS and JavaScript into the main entry point of the application:

```js
import "jquery";
import "samples-bootstrap-theme";
import "samples-bootstrap-theme/dist/css/auth0-theme.css";
```

### Installing and configuring icons

The theme makes use of certain icons, such as the link icon that appears on the home page. This guide will demonstrate how to add these icons using [Font Awesome](https://fontawesome.com/), although the same icons could be found on different icon packs.

Start by installing the Font Awesome core library and the icons:

```bash
npm install --save-dev @fortawesome/fontawesome-svg-core @fortawesome/free-solid-svg-icons
```

> **Note**: The `@fortawesome` package name is not a typo

Then, import the libaries into your application entrypoint:

```js
import { library } from "@fortawesome/fontawesome-svg-core";
import { faUser, faLink } from "@fortawesome/free-solid-svg-icons";
```

Using the icons depends on the technology stack you are using. Here are examples for Vue.js, React and Angular:

* [[Font Awesome for Vue Apps]]
* [[Font Awesome for React Apps]]
* [[Font Awesome for Angular Apps]]

### Installing and Using HighlightJS

[HighlightJS](https://highlightjs.org/) is used on some pages to show code/JSON snippets. HighlightJS must be bound to specific elements on the page. Example implementations for Vue, React, and Angular are below:

* [[HighlightJS for Vue Apps]]
* [[HighlightJS for React Apps]]
* [[HighlightJS for Angular Apps]]
