Brick.JS is a Web Application Framework built on [Node.js][nodejs],
intended to be used along with [Express][express].
[brick.js][brick.js] depends on [Express][express] and [brick-asset][brick-asset].

* [Express][express] is a minimal, unopinionated web framework for Node.js,
* [brick-asset][brick-asset] is a command-line tool, which provides static assets generation for Brick.JS sites.

## Node.js

Install Node.js according to documentations here: <https://nodejs.org/>

```bash
# Archlinux
yaourt -S nodejs
# Mac Homebrew
brew install nodejs
# CentOS/RedHat with EPEL repository
sudo yum install nodejs
```

## App Directory

Assuming you've successfully installed [Node.js][nodejs].
create a directory for your web application:

```bash
mkdir myapp && cd myapp
```

Initialize `myapp/` with a `package.json` via `npm init`:

```bash
npm init
```

This command will prompts you for entry point (Default to `index.js`).
Hit Enter to accept default.

## Install Brick.JS

`brick.js` is intended to work with `express`, and typically you'll need a template engine.
Now Install these packages in your `myapp/` directory:

```bash
npm install brick.js express brick-liquid --save
```

> [brick-liquid][brick-liquid] is a Liquid template engine for Brick.js.

## Install Brick-Asset

Static assets for Brick.JS site is generated via `brick-asset`,
which should be installed globally:

```bash
npm install brick-asset -g
```

Check your `brick-asset` installation:

```bash
# This should echo a version number
brick-asset --version
```

## Source Code 

<https://github.com/brick-js/brick.js/tree/master/examples/installation>

[nodejs]: https://nodejs.org/
[express]: http://expressjs.com/
[brick.js]: https://github.com/brick-js/brick.js
[brick-asset]: https://github.com/brick-js/brick-asset
[brick-liquid]: https://github.com/brick-js/brick-liquid