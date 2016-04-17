CSS and JS are internally modularized by prefixing (CSS) and scope wrapping (JS). Consider you have a module like this:

```
- modules/
  |- hello-world/
     |- index.html
     |- server.js
```

> [How to create a module?][create]

Let's add some CSS and JS!

### Directory Tree

```
- modules/
  |- hello-world/
     |- index.html
     |- server.js
     |- index.css
     |- client.js
```

### CSS File

Consider you provide the following `index.css`:

```css
body {
  background: #F9F9F9;
}
img {
  width: 36px;
  border-radius: 18px;
}
```

The output CSS at `localhost:3000/brick.js/site.css` should looks like:

```css
/* brick.js module: hello-world */
.brk-hello-world body {
  background: #F9F9F9;
}
.brk-hello-world img {
  width: 36px;
  border-radius: 18px;
}
```

CSS file from all modules are concatenated into the `site.css`.

### JS File

Your `client.js`:

```javascript
brk.console.log(brk.module + ' loaded');
```

Output JS at `localhost:3000/brick.js/site.js` looks like:

```js
window.brk.navbar=function(brk){
    brk.console.log(brk.module + ' loaded');
}
```

JS scope for each module is isolated by function wrappings. Console is override to easier usage, the output should be:

```
[hello-world] am logging
```

`brk` contains current module information. Eg: 

* `brk.module === 'helloWorld'` (camel-cased)
* `brk.console (an elegant console binded to current module!)
* `brk.elements === <root elements of current module>`

Note: *modules* can be included multiple times, do `mod.elements` is an array of all the root elements.

[create]: https://github.com/harttle/brick.js/wiki/a-simple-module