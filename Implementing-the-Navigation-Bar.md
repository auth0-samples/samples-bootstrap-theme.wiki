The navigation bar has a few different states. Firstly, it is a place to house the navigation links that allow the user to traverse the various pages of the site. It also contains a drop-down menu giving access to the user's profile page, and the ability to log out.

Logged-out state:

[[https://github.com/auth0-samples/samples-bootstrap-theme/blob/master/docs/images/navbar-logged-out.png]]

Logged-in state with menu expanded:

[[https://github.com/auth0-samples/samples-bootstrap-theme/blob/master/docs/images/navbar-normal.png]]

Additionally, given that the application is responsive, care must be taken to implement the navigation links and drop-down menu when the site is being viewed on small screens.

Normal state when viewing on small screen:

[[https://github.com/auth0-samples/samples-bootstrap-theme/blob/master/docs/images/navbar-collapsed.png]]

Expanded state for small screens:

[[https://github.com/auth0-samples/samples-bootstrap-theme/blob/master/docs/images/navbar-expanded.png]]

The majority of the markup is standard Bootstrap navigation bar implementation, with a couple of visibility helper classes that show or hide different parts depending on the size of the screen. Also, certain elements must be shown or hidden depending on whether the user is logged in or not.

> **Note**: The Auth0 logo is implemented as an inline `.svg` inside the CSS file, and so all that is needed by the implemenation is to add a `div` with a class of `logo`.

For the menu to work responsively and look correct in both small and large screen resolutions, the menu is implemented twice; one for small screens when the responsive menu kicks in, and again for large screen sizes. The different versions are hidden or shown based on the [Bootstrap display classes](https://getbootstrap.com/docs/4.0/utilities/display/#hiding-elements).

## The Code

Rather than provide an implementation for each framework, here is the complete annotated markup for the navigation bar that should be adapted to fit your own implemenation:

```html
<template>
  <div class="nav-container">
    <nav class="navbar navbar-expand-md navbar-light bg-light">
      <div class="container">
        <div class="navbar-brand logo"></div>
        <button
          class="navbar-toggler"
          type="button"
          data-toggle="collapse"
          data-target="#navbarNav"
          aria-controls="navbarNav"
          aria-expanded="false"
          aria-label="Toggle navigation"
        >
          <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="navbarNav">
          <ul class="navbar-nav mr-auto">
            <li class="nav-item">
              <a href="/" class="nav-link">Home</a>
            </li>
          </ul>
          <ul class="navbar-nav d-none d-md-block">

            <!-- Login button: show if NOT authenticated -->
            <li class="nav-item">
              <button
                id="qsLoginBtn"
                class="btn btn-primary btn-margin"
              >Log in</button>
            </li>
            <!-- / Login button -->

            <!-- Fullsize dropdown: show if authenticated -->
            <li class="nav-item dropdown">
              <a
                class="nav-link dropdown-toggle"
                href="#"
                id="profileDropDown"
                data-toggle="dropdown"
              >
                <!-- Profile image should be set to the profile picture from the id token -->
                <img src="profile.jpg" alt="Profile picture" class="nav-user-profile rounded-circle" style="width: 75px">
              </a>
              <div class="dropdown-menu dropdown-menu-left">
                <!-- Show the user's full name from the id token here -->
                <div class="dropdown-header">User's full name here</div>
                <a href="/profile" class="dropdown-item dropdown-profile">
                  <i class="fas fa-user mr-3"></i> Profile
                </a>
                <a href="#" class="dropdown-item">
                  <i class="fas fa-power-off mr-3"></i> Log out
                </a>
              </div>
            </li>
            <!-- /Fullsize dropdown -->

          </ul>

          <!-- Responsive login button: show if NOT authenticated -->
          <ul class="navbar-nav d-md-none">
            <button class="btn btn-primary btn-block">Log in</button>
          </ul>
          <!-- /Responsive login button -->

          <!-- Responsive profile dropdown: show if authenticated -->
          <ul class="navbar-nav d-md-none justify-content-between" style="min-height: 170px">
            <li class="nav-item">
              <span class="user-info">
                <!-- Profile image should be set to the profile picture from the id token -->
                <img alt="Profile picture" class="nav-user-profile d-inline-block rounded-circle mr-3" style="width: 75px">
                <!-- Show the user's full name from the id token here -->
                <h6 class="d-inline-block">User's full name here</h6>
              </span>
            </li>
            <li>
              <i class="fas fa-user mr-3"></i>
              <a href="/profile">Profile</a>
            </li>

            <li>
              <i class="fas fa-power-off mr-3"></i>
              <button class="btn btn-link p-0" id="qsLogoutBtn">Log out</button>
            </li>
          </ul>
        </div>
      </div>
    </nav>
  </div>
</template>
```