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
Another way of using label in our search example above is to use aria-labelledby  instead of aria-label

aria-labelledby will associate to the button name Search

`<input id="txtSearch" aria-labelledby="btnSearch" type="text" />`
`<button id="btnSearch">Search</button>`


## Label Placement

1. Labels are left aligned and input boxes to the right 
2. Labels on top of the input boxes

## Input types
Using the correct input type will let the user know what type of input is required

## Disabled and Read-only Fields
WCAG has the below rule to define disabled and readonly input fields

`<input type="text" disabled/>`
`<input type="text" readonly/>`

### Disabled fields                              
* Does not receive keyboard focus 
* Value is not submitted to server
*  Greyed out appearance
* Can't click into field
* Can't edit the value

### Readonly
* Receives keyboard focus
* Value is submitted to server
*  Greyed out appearance
* Can't click into field
* Can't edit the value

