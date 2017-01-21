##Here's a list in no particular order of some [current/next steps] to be taken.  Feel free to dig through the source code and hop on board

- The [API](https://github.com/blooprint/blooprint-api) is currently being tested for running with the UI. I'm getting a hang of tinkering with the whole JAR ... manifest ... yadda yadda.  Anyone have preferred methods to do this integration?
- The **redux** state needs to be persisted to storage for obvious reasons - applications tend to be closed and reopened from time to time.  Instead of a database like MongoDB or RethinkDB, **[redux-store](https://github.com/rt2zz/redux-persist)** looks promising to cover this functionality.

###See our [Role Call](https://github.com/blooprint/blooprint/wiki/Role-Call) page!

The Blooprint-API is in [production](https://github.com/blooprint/blooprint-api/releases) and is waiting upon a production release of [blooprint](https://github.com/blooprint/blooprint) to supply it to the user.
__________________________________

#for the [api](https://github.com/blooprint/blooprint-api)

##Java seemed to be the right fit

**one** - because it's open source - **two** - because Java can literally do everything you'd need a computer to do - **three** - because I was using Java while learning intro to OOP in the CS program at [RIT](https://www.rit.edu/), and ended up learning enough of it to run the [pixel stretch algorithm](https://github.com/blooprint/blooprint/wiki/Blooprint-API-Documentation) for the API.
__________________________________

#for the [desktop/web application](https://github.com/blooprint/blooprint)

##Node.JS seems to be the right fit

[Blooprint](http://www.blooprint.xyz) development goal is a desktop/web application built with [electron](electron.atom.io), [reactJS](https://facebook.github.io/react/), [webpack](https://webpack.github.io/), and [redux](http://redux.js.org/).  The designer interface is being built for the desktop browser projected upon a whiteboard.
