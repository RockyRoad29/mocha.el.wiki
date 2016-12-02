## Testing and debugging nodejs apps in emacs with mocha.el

> **WARNING** This is a draft document - tested for linux-based systems

# Simple workflow

## Prerequisites
  - install [nodejs](http://nodejs.org/) or better, wrap it with [nvm](https://github.com/creationix/nvm)
  - install globally some extra [nodejs packages](https://www.npmjs.com/)
    - optional, [trepanjs](https://github.com/rocky/trepanjs/wiki/Overview) is an alternative to builtin node debugger, "_better integrated in realgud_"

      ```
$ npm install -g trepanjs
```
  - in emacs,
    - setup realgud (optional) [wiki](https://github.com/realgud/realgud/wiki/How-to-Use)

      ```
M-x load-library realgud
```
  - TODO : there should be a way to do this from mocha.el when
  needed, maybe with _autoload_

## Setup your project

    $ mkdir my-node-project && cd $_

  - create `package.json`, used by *mocha.el* to identify your project root

        $ npm init -y

  - use mocha as a development dependency

        $ npm install -D mocha

  - Optional - create a .git/ tree, used by projectile to identify project root

        $ git init

    _I won't go into further details about git, it is not the purpose here._

## Write some tests for mocha

## Testing

## Debugging

### technical details

I was not able to get realgud working for me yet.

Maybe [this discussion on SO](https://github.com/realgud/realgud/issues/133) could help.
# Variants

## Using NVM

*nvm* takes care of your system path, so when `node` command is invoked
the active version should be used automatically.

For better compatibility, avoid changing the variable `mocha-node`

## Selecting your debugger : `mocha-debug-client`
___proposed feature___

As of [version 20160818.1456 of mocha.el](scotaj@7a658c112220),
`mocha-debug-*` command require and use `realgud:nodejs` .

This could be customized, and even left blank to use an external debugger.

I still find it useful to initiate the debugging session
from emacs, (focussing either on project, file, or specific test), and just
connect to this session remotely, with the same command, e.g
`trepanjs --attach`.


### Using realgud
I've not been able to get it working, but YMMV.

#### Using realgud:nodejs
This doesn't require any extra package to be installed.

_drawback_ : not well supported :
see [on realgud wiki](https://github.com/realgud/realgud/wiki/nodejs-notes)

#### Using realgud:trepanjs

### Using an external debugger

  1. Initiate the debugging session from emacs, with some `mocha-debug-*`
command.
  2. The __*mocha tests (debug)*__ buffer pops up but the compilation
is hanging, waiting for a debugger client to take control.

  3. run your external debugger (see examples below).
  4. if the compilation buffer is still hanging, kill the process :

     ```
     M-x kill-compilation
     ```
#### node debug

  1. From a terminal:

     ```
     $ node debug localhost:5858
     ```

#### trepanjs

  1. First make sure should have it installed. Globally is fine.

     ```
$ npm install -g trepanjs
```

  2. When the debugging session has been initiated, you can either
     ```
     $ trepanjs --attach
     ```

     or (doesn't always work for me :-/ )

     ```
     M-x trepanjs RET
     Run trepanjs (like this): trepanjs --attach
     ```
#### node-inspector
Full featured, in your browser.

[node-inspector](https://github.com/node-inspector/node-inspector)

## Using globally installed mocha - deprecated.

# mocha.el customization

## custom variables

## shortcuts

### legacy emacs
Put your preferred shortcuts here.

### with [projectile](https://www.emacswiki.org/emacs/Projectile)

We could configure `projectile-test-project` to use `mocha-test-project`.

### spacemacs w/ [`javascript` layer](http://spacemacs.org/layers/+lang/javascript/README.html)

## using hooks

# See also

  - https://www.emacswiki.org/emacs/DebuggingWithEmacs
  - https://github.com/realgud/realgud/wiki/How-to-Use
