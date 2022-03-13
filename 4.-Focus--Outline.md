Thin blue outline which appears on focusable elements - without outline it's difficult for the user to know where the users are on the page while navigating using keyboard. 

Few techniques to use for outline if the default blue outline is appearing on the page.
1. **Change the color of the outline**
Add :focus selector in CSS

            a:focus, button:focus{ outline-color: orange}

2. **Changing the color of entire element on focus. example buttons change color on focus** 

           button:focus{ background-color: orange; color: white}

3. **Remove outline box and underline link text** 

           a:focus{outline:none; text-decoration: underline;}