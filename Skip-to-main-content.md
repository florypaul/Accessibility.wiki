# Skip to main content 
### Also called as  WCAG 2.4.1: Bypass Blocks

Certain page content like the navigation items are not required to be read through on every single page load. Screen readers are specially affected by this if they are made to listen to the whole menu on every single page. Users should be given an option to skip directly to the main content of the page. 

## How to achieve this - It will show on Tab
1. Using HTML 5 Structural Elements (Landmark elements)

          <header><main><aside><footer>

2. Adding Skip to main content link

  (1) In the very beginning of the page element add Skip link

`<a class="skip-link" href="#main-content" >Skip to main content</a>`

  (2) In the main content

     `<main id="main-content" tabindex="-1">`
  (3) Adding css to hide skip to main content link on page load

   `.skip-link{ display:inline-block; position:absolute; z-index:2; top:0; left: -10000px}`

    `.skip-link:focus{left: 0}`