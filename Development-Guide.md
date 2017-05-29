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

Note - Ideally these would be followed when possible and any old code not following it should be updated. 

## Project structure

### ./routes

Routes for a given resource should be located in a file named after the resource in the routes folder. Routes that handle JSON fetch requests from the front-end application should fall under the /api/ path, and follow the typical restish pattern: 

```
create → POST    /api/resource
read   → GET     /api/resource[/id]
update → PUT     /api/resource/id
delete → DELETE  /api/resource/id
```

JSON api route payloads should put its data in an object corresponding to the resource being requested. If an error or exception occurs on the server, an end-user friendly message should be returned to under the error key. The technical error should be logged to the server console.

### ./middleware

Contains middleware related functions and setup should be placed in the middleware folder. Where and how each of them are used will likely depend on the middleware.


### ./resources

Any text resources/fixtures that need to be used elsewhere in the application can be put in the resources folder. So far this includes things like cli help text, config-items.toml, and sql files.


### ./models

Any interaction with nedb instances now goes through defined models. The models with database access usually follow a pattern inspired by this blog post which in turn is inspired by mongoose models: http://timjrobinson.com/how-to-structure-your-nodejs-models-2/


### ./lib (misc utility functions)

The lib folder is sort of a junk drawer for functions and other misc utils. 
