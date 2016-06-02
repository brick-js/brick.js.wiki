[Template engines][template-systems] are used to generate dynamic Web pages.
While multiple template engines are supported, this post takes a single [Liquid][brick-liquid] engine for demonstration.

> Before you move forward, it's strongly recommended to read the [[Quickstart]] first.

## Register a Template Engine

The entry `index.js` of your WebApp should contain these lines:

```javascript
var brickJs = require('brick.js');
var Liquid = require('brick-liquid');

var brk = brickJs();
brk.engine('.html', new Liquid());   // Liquid engine for .hbs file
```

After `brk` instance is initialized, we register a [Liquid][brick-liquid] template engine for `.html` views.
Your views will be rendered as a [Liquid][liquid] template.

## Dynamic Content

The context object passed by `done` callback (see: [[REST Routers]]) will be rendered into corresponding views.

`bricks/hello-world/router.js`:

```javascript
exports.url = '/';
exports.get = function(req, done, fail){
    done({
        title: 'Hello World'
    });
};
```

`bricks/hello-world/view.html`:

```liquid
<html>
<body>
  <h1>{{title}}</h1>
</body>
</html>
```

The `title` will be injected into the `<h1>`, and the rendered HTML for `bricks/hello-world` will be:

```html
<html>
<body>
  <h1>Hello World</h1>
</body>
</html>
```

## For Loop

[For Loop][liquid.iteration] is a common syntax for template engines. For example, we need to show a list of users:

```javascript
exports.get = function(req, done, fail){
    done({
        title: 'Hello World',
        users: [{
            name: 'Alice',
            gender: 0
        },{
            name: 'Bob',
            gender: 1
        }]
    });
};
```

In Liquid, `{% for %}` is used to iterate within an array:

```liquid
  <h1>{{title}}</h1>

  {% for user in users %}

    <h2>{{user.name}}</h2>   
    <p>{{user.gender}}</p>

  {% endfor %}
```

This will be rendered as:

```html
  <h1>Hello World</h1>

  <h2>Alice</h2>   
  <p>0</p>

  <h2>Bob</h2>   
  <p>1</p>
```

## If/Else

[If/Else][liquid.if] is used to establish a simple control flow using bool expressions.
For example, we need to output `"Male"` for `user.gender==1`, and `"female"` for `0`.

```liquid
  {% for user in users %}

    <h2>{{user.name}}</h2>   

    <p>
    {% if user.gender == 1 %}
      Male
    {% else %}
      Female
    {% endif %}
    </p>

  {% endfor %}
```

The rendered HTML:

```html
<h2>Alice</h2>
<p>Female</p>

<h2>Bob</h2>
<p>Male</p>
```

## Filters

In liquid, [Filters][liquid.filters] are used to change the output of context objects, they're separated by `|`.

For example, we need to change the output of `user.birthday`:

```javascript
exports.get = function(req, done, fail){
    done({
        users: [{
            name: 'Alice',
            gender: 0,
            birthday: new Date(1991, 4, 13)
        },{
            name: 'Bob',
            gender: 1,
            birthday: new Date(1993, 2, 20)
        }]
    });
};
```

We can apply `date` filter to `user.birthday`:

```liquid
  {% for user in users %}

    <h2>{{user.name}}</h2>   
    <p>{{user.birthday | date: '%Y-%m-%d'}}</p>

  {% endfor %}
```

The rendered HTML:

```html
<h2>Alice</h2>
<p>1991-05-13</p>
<h2>Bob</h2>
<p>1991-03-20</p>
```

For more Liquid filters, refer to [Liquid Documentation][liquid].

## Write a Custom Filter

It's useful to write custom filters for your business logic.
For example, we need `user.gender` to be transformed into `"male"` or `"female"` by a `gender` filter:

```
<p>{{user.gender | gender}}</p>
```

Now it's time to implement the `gender` filter!

Before you register the `liquid` engine to the `brk` instance,
you're allowed to register custom filters to the `liquid` instance:

```javascript
// file: index.js
var liquid = new Liquid();

liquid.registerFilters({
    gender: function(g){
        return g ? 'Male' : 'Female';
    } 
});

brk.engine('.html', liquid);
```

Then we make use of the `gender` filter within the `view.html`:

```liquid
  {% for user in users %}

    <h2>{{user.name}}</h2>   
    <p>{{user.gender | gender}}</p>

  {% endfor %}
```

The rendered HTML:

```html
<h2>Alice</h2>
<p>Female</p>

<h2>Bob</h2>
<p>Male</p>
```

For more `brick-liquid` usage, see the [brick-liquid Documentation][brick-liquid].

## Multiple Engines

It's possible to use different engines according to file extention in [Brick.JS][brick.js]:

```javascript
var Liquid = require('brick-liquid');
var Hbs = require('brick-hbs');

brk.engine('.html', new Liquid());   // Liquid engine for .hbs file
brk.engine('.hbs', Hbs.brick());     // Handlebars engine for .hbs file
```

Thus `view.html` will be rendered by `new Liquid()`, and `view.hbs` will be rendered by `Hbs.brick()`.
Before doing this, make sure your [`config.view`][config.view] contains these template filenames:

```javascript
var brk = brickJs({
    view: ['view.hbs', 'view.html']
});
```

## Source Code

<https://github.com/brick-js/brick.js/tree/master/examples/template-engines>

[liquid.if]: https://shopify.github.io/liquid/tags/control-flow/#if
[liquid.filters]: https://shopify.github.io/liquid/basics/introduction/#filters
[liquid.iteration]: https://shopify.github.io/liquid/tags/iteration/
[liquid]: https://shopify.github.io/liquid/basics/introduction/
[config.view]: https://github.com/brick-js/brick.js#view
[template-systems]: https://en.wikipedia.org/wiki/Web_template_system
[brick.js]: https://github.com/brick-js/brick.js
[brick-liquid]: https://github.com/brick-js/brick-liquid