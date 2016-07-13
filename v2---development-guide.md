To work on sqlpad, clone or download repo and run ```npm install``` inside the root sqlpad directory. This will install any npm modules used within the sqlpad app as well as any development tooling.

Quick overview of the sqlpad stack as of v2.x.x:

- express web server
- nedb for local embedded database
- server-side view templates in ejs
- front-end view in react
- browserify bundles client-side js files together
- babel for modern javascript preprocessing
- mocha, chai, and istanbul for testing

## Development Scripts

npm scripts are used to manage commonly run tasks during development

```npm start``` will start a sqlpad instance using server.js directly using nodemon. On a file change, nodemon will restart the server.js process, allowing for rapid development/testing. 

```npm test``` will run mocha tests defined in /test

To generate test coverage, you may run ```npm run coverage```. Istanbul test coverage is not run during ```npm test``` since it takes a bit more time. 

```npm run bundle``` will run browserify and bundle client js files for production deployment. 

```npm run bundle-dev``` will run the bundle script, but tailored for development purposes. The process will stay running, and re-bundle js files on any file changes. React is left in development mode, and source maps are also generated. 

If ```npm start``` does not fit your use case, you may want to consider running server.js directly. You should be able to substitute the ```sqlpad --whatever --flags``` with ```node server.js --whatever --flags``` and things work just fine.
