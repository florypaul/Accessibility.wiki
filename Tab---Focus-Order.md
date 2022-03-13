# **Tab index   order of focus on elements**

Left to right
Top to bottom

1. tabindex="-1"   Can tab with the keyboard, but can set focus programmatically
2. tabindex="0"    Can tab to element focus order determined by the HTML using keyboard
3. tabindex="1/2/3..." Can tab to element focus order to the value in the attribute.

Avoid using tabindex="1/2/3"  rather arrange the elements in HTML DOM order

