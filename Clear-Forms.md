## Labelling an input box

`<label for="name"> Enter your Name</label>
<input id="name" type="text" />`

_Allow the user to select a radio option on click of label as well, not just on the click of radio button_

## ARIA Labelling
To make the labels available only for the screen reader users only. User aria-label only if the visual context is clear. 

Example of Search

`<input id="txtSearch" aria-label="Search" type="text" />`

`<button id="btnSearch">Search</button>`

_here search label is not required as button is also having Search text_

## Aria Labelledby
Another way of using label in our search example above is to use aria-labelledby 

`<input id="txtSearch" aria-labelledby="btnSearch" type="text" />`
`<button id="btnSearch">Search</button>`






