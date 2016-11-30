> **WARNING** This is a draft document - tested for linux-based systems
# Simple workflow
## Prerequisites
  - install [nodejs](http://nodejs.org/) or better, wrap it with [nvm](https://github.com/creationix/nvm)
  - install globally some extra [nodejs packages](https://www.npmjs.com/)
    - optional, [trepanjs](https://github.com/rocky/trepanjs/wiki/Overview) is an alternative to builtin node debugger, "_better integrated in realgud_"

        $ npm install -g trepanjs

  - in emacs,
    - setup realgud (optional) [wiki](https://github.com/realgud/realgud/wiki/How-to-Use)

          M-x loadpackage realgud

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

# Variants
## Using NVM
nvm takes care of your system path, so when `node` command is invoked
the active version should be used automatically.

For better compatibility, avoid changing the variable `mocha-node`

## Using other debugger clients -
__proposed feature__
As of current official version of [mocha.el](https://github.com/scottaj/mocha.el)
[commit](scotaj@7a658c112220), `mocha-debug-*` command require and use `realgud:nodejs` .

This could be customized, and even left blank to use an external debugger.
### Using realgud:trepanjs

### Using [node-inspector](https://github.com/node-inspector/node-inspector)


## Using globally installed mocha - deprecated.

# mocha.el customization
## custom variables
## shortcuts
### legacy emacs
### with [projectile](https://www.emacswiki.org/emacs/Projectile)
We could configure `projectile-test-project` to use `mocha-test-project`.

### spacemacs w/ [`javascript` layer](http://spacemacs.org/layers/+lang/javascript/README.html)
## using hooks
# See also
  - https://www.emacswiki.org/emacs/DebuggingWithEmacs
  - https://github.com/realgud/realgud/wiki/How-to-Use
