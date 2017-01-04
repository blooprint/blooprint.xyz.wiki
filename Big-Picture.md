##First off, what is **[version control](https://en.wikipedia.org/wiki/Version_control)**?

###...and, **why** does it matter here?

We like to think that a human is just as capable as a computer.  The fact is, this just isn't true.  We're not good enough to precisely construct large tasks individually.  The argument remains, **however**, that the intuition of a human is much more valuable than the speed and precision of a computer.  Without getting into the details about how a computer can actually perform [more intuitively than a human](https://www.youtube.com/watch?v=bD31mQLuf8A), I'm going to leave this point with -> Humans, when collectively working together, are able to perform equally significant complex tasks as a computer, such as putting a human on the moon, building a skyscraper, etc.  Computers obviously help crunch redundant processes along the way, but before any complex task can be achieved, all those involved are undoubtedly going back to the drawing board, **literally**.  

##Back to the **drawing board**

Blooprint.xyz is a handwriting design platform giving the user total control over the use and interactivity of their own work.  It serves as an **origins mediator** (see **[version control](https://en.wikipedia.org/wiki/Version_control)**) of generated designs, handwriting, and added text.  Specifically, Blooprint is in the business of maintaining what is right and what isn't.

#concept structure per case

- **problems**
 - **solutions**
 - **optimism**

___________________________________________

##INTERNET vs INTRANET

####the reason for a DISTRIBUTED version control system

- [issue](https://github.com/webpack/webpack.js.org/issues/107)
- [same issue](https://github.com/webpack/webpack/issues/2142)
 - blooprint server runs on local machine in order for node.js to interact with camera
 - closed networks (**intranets**) act as their own repositories - static web data (blooprint images) can then be pushed (like - 'git push') to the parent static repository anywhere else across the internet
 - **benefits** - better appeal for the proprietary industry - in-house networks
 - think of it this way, the reason **[Git](https://git-scm.com/)** (a **distributed** version control system) works on a static document folder (repository) is because **everyone** has a copy of the last updated version.  this means no one knows the current state of the blooprint - when it comes time to merge an update to the master copy, the only thing that then happens is an email is sent containing the static files that contain changes to the repository originator.  if accepted, the blooprint is now **distributed** as a new version

After exhausting the search, [the verdict](https://github.com/webpack/webpack.js.org/issues/107):
- **using webpack with backend modules - [here](http://jlongster.com/Backend-Apps-with-Webpack--Part-I)**