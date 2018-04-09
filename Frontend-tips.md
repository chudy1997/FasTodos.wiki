Technologies:
* React.js
* JQuery ($)
* SASS (.scss)
* Some style library (maybe Bootstrap)

To create new component e.g. 'Header' inside 'App' component:
* create new directory inside 'App' directory
* create header.js and header.scss
* create component in header.js (class extending Component)
* style it in header.scss

To use it then you put <Header/> in another component.

Additionally you can pass arguments to components e.g. <Header age=18/> and then read it inside component.