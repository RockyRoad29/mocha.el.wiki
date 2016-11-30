## Testing and debugging nodejs apps in emacs with mocha.el

> **WARNING** This is a draft document - tested for linux-based systems

### Prerequisites
  - install nodejs or nvm
  - install globally some extra nodejs packages
        $ npm install -g trepanjs # optional, alternative to builtin node debugger

  - in emacs, 
    - setup realgud (optional)

          M-x loadpackage realgud

### Setup your project

    $ npm init -y # creates package.json, used by mocha.el to identify your project root
    $ npm install -D mocha # use mocha as a development dependency
    $ git init    # Optional - creates a .git/ tree, used by projectile to identify project root

### Write some tests for mocha

### Variants
#### Using NVM
nvm takes care of your system path, so when `node` command is invoked
the active version should be used automatically.

For better compatibility, avoid changing the variable `mocha-node`

#### Using realgud:trepanjs

#### Using globally installed mocha
deprecated.

### mocha.el customization
#### shortcuts
#### using hooks
