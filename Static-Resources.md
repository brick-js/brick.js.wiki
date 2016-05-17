[Brick.JS][brick.js] takes care of the Stylesheets and JavaScripts defined within a *brick*.
Site CSS/JS should be generated before the App start. This article presents:

1. how to organize CSS/JS files for your brick, and
2. how to generate site CSS/JS from brick CSS/JSs

## Brick CSS/JS Organization

* Stylesheet files with names like `style.css`, `style/*.css` will be recognized by Brick.JS. 
* JavaScript files with names like `client.js`, `client/*.js` will be recognized by Brick.JS.

```
myapp
├── public/
└── bricks/
    ├── hello-world/
    |   ├── view.html
    |   ├── style/
    |   |   |─ index.css
    |   |   |─ footer.less
    |   |   └─ banner.less
    |   └── client.js
    └── user-panel/
        ├── view.html
        ├── style.css
        └── client/
            |─ index.js
            |─ foo.js
            └─ bar.js
```

[[CSS Widgetization]] and [[Client-Side CommonJS]] explains how [Brick.JS][brick.js] concat your Stylesheets/JavaScripts.

> Brick.JS also support LESS file with `.less` suffix, such as: `style.less`, `style/*.less`.
>
> Sass is not supported currently, see [[CSS/JS Processor Interface]] for a contribution guide.

## Site CSS/JS Generation

Install [brick-asset][brick-asset.npm] globally:

```bash
npm install -g brick-asset
```

Generate `./public/site.js` and `./public/site.css`:

```bash
brick-asset all
```

> `brick-asset` can be called programmatically, or as a Gulp Task. 
> For details, see: <https://github.com/brick-js/brick-asset>

The generated CSS/JS should be imported into your HTML template manually. For example:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <link rel="stylesheet" href="/site.css">
</head>
<body>
  <script src="/site.js"></script>
</body>
</html>
```

## Source Code

<https://github.com/brick-js/brick.js/tree/master/examples/static-resources>

[brick.js]: https://github.com/brick-js/brick.js
[brick-asset.npm]: https://www.npmjs.com/package/brick-asset