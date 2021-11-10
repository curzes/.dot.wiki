# App dev

## Install VNM

Run the VNM install script:

`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash`

In your .zshrc export the NVM_DIR by inserting thins line:

```
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
```

### Usage

To download, compile, and install the latest release of node, do this:

`nvm install node`

To install a specific version of node:

`nvm install 14.7.0`

You can list available versions

`nvm ls-remote`

And then in any new shell just use the installed version:

`nvm use node`

## Install expo

Install expo-cli by runging:

`npm install --global expo-cli`

In order to run expo you MAYBE have to export the openssl-legacy-provider, you can write it in your shell or put it in the
start script in package.json

`export NODE_OPTIONS=--openssl-legacy-provider`
