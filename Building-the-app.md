
Build steps (needs more work):

install needed stuff (npm install in root folder and settings-src)

transpile TypeScript (tsc)

pack (cd settings-src, npm run build) *

run (cd .., homey app run or homey app build)

* I seem to need to run "set NODE_OPTIONS=--openssl-legacy-provider" to build on Windows.