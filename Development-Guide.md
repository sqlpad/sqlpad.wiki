To work on sqlpad, clone or download repo and run ```npm install``` inside the root sqlpad directory. This will install any npm modules used within the sqlpad app as well as any development tooling.

Quick overview of the sqlpad stack as of v2.1.x:

- Backend: Node.js with express. Data stored in nedb, a local/embedded/in-memory database.
- Frontend: React, bundled by a forked react-scripts.
- mocha, chai, and istanbul set up for testing, but testing remains light.

## Development Scripts

npm scripts are used to manage commonly run tasks during development

```npm run start-server-dev``` and ```npm start``` will start a sqlpad instance using server.js directly using nodemon. On a file change, nodemon will restart the server.js process, allowing for rapid development/testing. 

```npm run start-client-dev``` and ```npm run build-dev``` will run the webpack dev-server, linting and reloading pages when changes are detected.

If ```npm start``` does not fit your use case, you may want to consider running server.js directly. You should be able to substitute the ```sqlpad --whatever --flags``` with ```node server.js --whatever --flags``` and things work just fine.

```npm run build``` will run react-scripts and bundle client js files for production deployment. 

```npm test``` will run mocha tests defined in /test

To generate test coverage, you may run ```npm run coverage```. Istanbul test coverage is not run during ```npm test``` since it takes a bit more time. 