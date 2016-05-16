[Brick.JS][brick.js] takes care of the Stylesheets and JavaScripts defined within a *brick*.
See [[CSS Widgetization]] and [[Client-Side CommonJS]].
This article presents how to generate these Static Resources in [Brick.JS][brick.js].

There are generally 2 ways to do this:

1. Call [`brick-asset`][brick-asset.npm] via Command Line Interface.
2. Call [`brick-asset`][brick-asset.npm] programmatically.

The generated CSS and JS should be linked into your HTML template manually. For example:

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

## Command Line Tool

Install [brick-asset][brick-asset.npm] globally:

```bash
npm install -g brick-asset
```

Generate `./public/site.js` and `./public/site.css`:

```bash
brick-asset all
```

> For details, see: <https://github.com/brick-js/brick-asset>

## Programmatically

```javascript
var asset = require('brick-asset');
var promise = asset.src('./bricks');
promise
  .then(function(){
    asset.js().then(src => console.log(src));
    asset.css().then(src => console.log(src));
  });
```

> For details, see: <https://github.com/brick-js/brick-asset>

## Gulp Task

Here's a [Gulp][gulp] file generating `public/site.css` and `public/site.js`:

```javascript
var asset = require('brick-asset');

gulp.task('js', function() {
    return asset.src('./bricks')
        .then(x => asset.js())
        .then(css => file('site.js', css, {src: true})
            .pipe(gulp.dest('public')));
});

gulp.task('css', function() {
    return asset.src('./bricks')
        .then(x => asset.css())
        .then(css => file('site.css', css, {src: true})
            .pipe(gulp.dest('public')));
});
```

[brick.js]: https://github.com/brick-js/brick.js
[brick-asset.npm]: https://www.npmjs.com/package/brick-asset
[gulp]: http://gulpjs.com/