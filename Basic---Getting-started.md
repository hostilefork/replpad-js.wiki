# Running JS files where CORS is enabled

    js-do https://cdn.jsdelivr.net/npm/js-cookie@2/src/js.cookie.min.js

# Evaluating JS in the console

    js-do {var foo = 'test'}

This places variables and functions in the global JS environment e.g. window.foo now has a value of 'test'

# Sending a JS value back to Rebol

   ‌js-do {reb.Elide("user:", reb.T(Cookies.get('name')))}

The JS function reb.T or reb.Text evaluates its contents (in this case a function to grab a cookie named 'name' from the environment ), and this value is used by the JS function reb.Elide to create a rebol value named _user_ with the JS value returned by reb.T

So, if the value of the cookie named _name_ is "Graham", then the rebol variable _user_ now has "Graham" as its value.