CSS and JS are internally modularized by prefixing (CSS) and scope wrapping (JS). Consider you have a module like this:

```
- bricks/
  |- hello-world/
     |- index.html
     |- server.js
```

> [How to create a brick?][create]

Let's add some CSS and JS!

### Directory Tree

```
- bricks/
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

Brick.js will generate and inject CSS to your site like this:

```css
/* brick: hello-world */
.brk-hello-world body {
  background: #F9F9F9;
}
.brk-hello-world img {
  width: 36px;
  border-radius: 18px;
}
```

CSS file from all bricks are concatenated into the `site.css`.

### JS File

Your `client.js`:

```javascript
console.log('am loaded');
```

Output JS at `localhost:3000/brick.js/site.js` looks like:

```js
window.brk.navbar=function(brk){
    console.log('am loaded');
}
```

JS scope for each brick is isolated by function wrappings. Console is override to easier usage, the output should be:

```
[hello-world] am logging
```

`brk` contains current brick information. Eg: 

* `brk.name === 'helloWorld'` (camel-cased)
* `brk.console (an elegant console binded to current brick!)
* `brk.elements === <root elements of current brick>`

Note: *bricks* can be included multiple times, do `mod.elements` is an array of all the root elements.

[create]: https://github.com/brick-js/brick.js/wiki/What's-a-brick%3F