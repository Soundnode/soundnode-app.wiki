**For**

- Maintainability 
- Reduce the effort needed to read and understand source code
- Enhance source code appearance (for example, by disallowing overly long names or unclear abbreviations).

Please follow the Architecture/Convention showed below.

If what you are developing is a component the CSS file must be a separate file inside [this folder](https://github.com/Soundnode/soundnode-app/tree/master/app/public/stylesheets/sass/_components)

lowerCamelCase with snake_case name convention.

**e.g:**

HTML:

`<div class="searchBox">` <br>
  `<label id="search" class="searchBox_inner">` <br>
     `<input type="text" class="searchBox_inner_field">` <br>
  `</label>` <br>
  `<input type="button" value="submit" class="searchBox_sendButton">` <br>
`</div>`

CSS:

`.searchBox {}` <br>
`.searchBox_inner {}` <br>
`.searchBox_inner_field {}` <br>
`.searchBox_button {}` <br>