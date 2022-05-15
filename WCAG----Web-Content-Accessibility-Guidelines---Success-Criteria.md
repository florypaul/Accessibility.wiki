# **WCAG Success Criteria** -
 https://www.w3.org/WAI/WCAG21/quickref/?showtechniques=311%2C413%2C242#page-titled

## Keyboard 
1. WCAG 2.1.1: Keyboard  -  Level A criterion - All functionality is operable by the keyboard alone
2. WCAG 2.1.4: Character Key Shortcuts -  Level A criterion
 (adding functionality like example removing box elements on pressing "R" on the keyboard. This is achieved through JavaScript
3. WCAG 2.4.3: Focus Order
4. WACG 2.1.2: No Keyboard Trap - Level A criterion  (focus can be move away from a component using the keyboard)
5. WCAG 2.4.1: Bypass Blocks - Level A criterion (Skip repeated content block to main content)

## Forms
1. WCAG 3.3.2: Labels or Instructions - Level A criterion. All user inputs should have labels. Programmatically link labels to form controls
2. WCAG 1.3.5: Identify Input purpose (recent addition - part of WCAG 2.1) - Level AA criterion
*purpose of field must be programmatically clear, if it's a recognized type
3. WCAG 1.1.1 Non-text Content - example CAPTCHA control

## Form validation Error messages
1. WCAG 3.3.1 Error Identification - Level A criterion - Covers all form error messages
2. WCAG 4.1.3: Status Messages - Level AA criterion (recent addition of WCAG 2.1)
Status messages, such as validations must be identified programmatically.
3. WCAG 3.3.3 Error Suggestion - Level AA criterion 
This suggests that the error should not just be pointed out but suggest how to correct the issue. Applies only if possible but not to compromise with security issues.
4. WCAG 3.3.4 - Error Prevention - Level AA criterion 
* Applies only to Forms that cause
1. Legal commitment
2. Financial transaction
3. Modify / delete significant data

## HTML guidelines
1. `<!doctype html>`  - Level A 4.1 .1 - for Parsing
2.  `<html lang="en">` - Language of page - Level A 3.1.1  ( ISO 639-1 Language codes - https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) 
3. Meta tags `<meta charset="character_set"> `  and `<meta http-equiv="X-UA-Compatible" content="IE=edge"> ` character encoding
 (Depending upon what Microsoft browsers you support you may not need to continue using the X-UA-Compatible tag. If you need to support IE9 or IE8, then I would recommend using the tag. If you only support the latest browsers (IE11 and/or Edge) then I would consider dropping this tag altogether. Ref- https://stackoverflow.com/questions/6771258/what-does-meta-http-equiv-x-ua-compatible-content-ie-edge-do )
4. <title> - Level A 2.4.2 - Page Title
* provide descriptive title
* unique title for each and every page - great for SEO as well
5. Setting viewport for responsive designing tags - Level AA 1.4.4 - Resize text
`<meta name="viewport" content="width=device-width, initial-scale=1.0 maximum-scale=1 user-scalable=1">` **Never give this way**

    *  **_Recommended way is_** `<meta name="viewport" content="width=device-width, initial-scale=1.0 shrink-to-fit=no">`
    * Use CSS relative units - either rem or em (help user is able to increase text
    * Text resize up to 200% should be allowed 1.4.1

6. Use HTML5 elements - Chunking content sections using Landmarks - Level A 1.3.1 - Info and Relationships
*  * ` <header> <nav> <main> <footer> <aside>` (users use special keyboard combinations to got to any of these sections directly)
*  * (main can be used only once per page) 
*  * if you are using one element more than once then distinguish using aria-label - 
*    example: `<nav aria-label="site"> (in header)`
*             `<nav aria-label="page"> (in aside)`
*             `<nav aria-label="site quick links"> (in footer)`

7. Heading tags - provides Table of contents for your page - h1 through h6 tags -Level A 1.3 .1 - Info and Relationships again and as part of meeting Level A 2.4 .6 -Headings and Labels.
    * h1 tag is mandatory tag  
        - content of the `<title>` should match the h1 tag 
        - h1 should be the first tag in your `<main>` section
    * headings should be in order -  h1,then h2 then h3 like sections and sub sections
8. Using right List - Level A 1.3.1 Info and Relationships - Logical structure - turn off css and check 
` * <ol>  - displaying numbers - steps `
 `* <ul> `
 `* <dl><dt> lists (example of dl dt list - FAQ page)`

9. Navigations - putting nav links in ul tag - Level A 1.3.1 Info and Relationships
10. Images - screen readers can't read content of images 
   * For words on page - use texts instead of images 
11. Consistent navigation Level AA 3.2.3 - if header nav is to appear on all the pages in a website then keep it's place/order consistent
12.  Multiple ways to reach website content - Level AA - 2.4.5 Allow user to access content from anywhere on the website 
    - example search input box with role="search", input type="search"
    - using sitemaps page 
13. Link purpose - Level A 2.4.4 
    * Links should be descriptive example `<a> here </a> `` <a>read more </a> `is not informative 
    * Add informative text and then use visually hidden text or bootstrap sr-only css class to hide text
14. WCAG 2.4.1: Bypass Blocks - Level A criterion - skip link - this should be first element in the header section
15. Using tables for logical structuring - Level A 1.3 .1 for Info and Relationships (screen readers provide shortcut keys to access tables)
    Important elements of table structure:
*         1. table `<caption> `tag - first child of a table
*         2. grouping sections `<thead><tfoot><tbody>`  tfoot tag always goes before the body
*         3. th tags for table headers
*          4. Adding scope attributes like row, col, rowgroup, colgroup
*          5. Adding scope="col" to table heading tags` <th scope="col">Products</th>`
*          6. If the heading is in a row then use scope="row" <th scope="row">Basic web search</th>`
*          7. Use scope=colgroup if you are merging 2 columns in a table eg. 
               `<th id="basic" colspan="2" colgroup="2">Basic Items </th> <td headers="basic"></td> `
*          8. adding table summary - deprecated in HTML5 - so use sr-only table description for screen reader users
*          9. Avoid complex tables- avoid using spanned columns and rows
16. Forms


