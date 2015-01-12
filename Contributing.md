### The `Browsercheck` class
The part where the magic happens is in [`browsercheck.js`](https://github.com/kvendrik/browser-check.js/blob/master/dev/js/classes/browsercheck.js). This is where the code is being checked against the caniuse.com database and an object with results is returned to the UI object which then inserts the results into the view.

`browsercheck.js` is the part that can be reused for other applications which is why there is currently only documentation present for this part of the tool. If you'd like to contribute we'd like to ask you to contribute the the `Browsercheck` class as thats the core of the product which means contributing to this will have the most impact.

Documentation on the `Browsercheck` class can be found on its [wiki page](https://github.com/kvendrik/browser-check.js/wiki/Browsercheck.js).

### How to contribute?

1. Fork & Clone this repository
2. Install devDependencies using `sudo npm install`
3. Run `grunt` which starts a server on `127.0.0.1:9000` and listens for changes
4. Code and go wild :+1:
5. Commit with a commit message that follows [these](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html) standards.
6. Push to your forked repo.
7. File a pull request and we'll look into it ASAP. :)