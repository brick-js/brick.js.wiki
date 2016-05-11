Brick.JS is a Web Application Framework built on [Node.js][nodejs].
You'll need install [Node.js][nodejs], [brick.js][brick.js], 
and [brick-asset][brick-asset] which provide static assets generation.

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

Install `brick.js` in your `myapp/` directory:

```bash
npm install brick.js --save
```

Now your `myapp/package.json` should contain a line like this:

```
"brick.js": "x.x.x"
```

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

[nodejs]: https://nodejs.org/
[brick.js]: https://github.com/brick-js/brick.js
[brick-asset]: https://github.com/brick-js/brick-asset